---
title: "Lección 2 - Añadir valoraciones por estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de los juegos, revisar la modificación en un navegador reenviado y combinarla como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar tu primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página de inicio todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada con Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño en el proyecto;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de los juegos de la página de inicio solo muestran el título, la categoría, la editorial y la descripción. Como ejercicio inicial, pedirás al agente que muestre la valoración existente en cada tarjeta: un cambio pequeño y autónomo, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el lugar en el que trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de la CLI utiliza el repositorio y la rama de Git que están actualmente activados en el terminal, en lugar de crear un árbol de trabajo dedicado. Las conversaciones guardadas permiten volver a la misma conversación más adelante, mientras que los archivos y la rama siguen siendo el estado normal de Git en el disco.

Dentro de una conversación verás tres elementos: tus prompts y las respuestas del agente, la actividad de herramientas del agente mientras explora y edita archivos y los cambios que puedes inspeccionar con `/diff`.

## Iniciar una conversación y solicitar el cambio

Iniciemos una conversación nueva para comenzar a implementar la función.

1. Vuelve al codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Si aún no está abierto, inicia Copilot con el siguiente comando:

   ```bash
   copilot --yolo
   ```

4. Inicia una nueva sesión con el comando de barra `/new` y pulsa <kbd>Enter</kbd>.
5. Utiliza el siguiente prompt para solicitar el cambio:

   ```plaintext
   Muestra la `starRating` de cada juego sobre 5 en las tarjetas de la página de listado. Si la valoración es nula, muestra «Sin valoración». Conserva la disposición actual de las tarjetas, añade pruebas y ejecuta las comprobaciones pertinentes.
   ```

Copilot explora el proyecto, localiza los archivos utilizados para mostrar los detalles de los juegos y crea el código necesario. ¡Ya has añadido una nueva función con Copilot CLI!

## Revisar la comparación

Todos los cambios generados por inteligencia artificial merecen una revisión antes de combinarse, incluso los pequeños. Exploremos los cambios directamente aquí, en Copilot CLI.

1. Introduce `/diff` e inspecciona todos los archivos modificados.
2. Confirma que la tarjeta del juego muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones ejecutadas por Copilot y pídele que corrija cualquier fallo.
5. Cuando hayas terminado la revisión, pulsa <kbd>Esc</kbd> para salir de la pantalla de comparación.

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de inteligencia artificial generativa, no es determinista, el código exacto puede variar. Revisa el comportamiento en lugar de esperar una única implementación exacta.

## Comprobar los cambios

Por supuesto, no debemos limitarnos a leer el código y suponer que funciona. Pidamos a Copilot que inicie el sitio web para poder examinar la interfaz de usuario (UI) actualizada en el navegador reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Inicia la aplicación para que pueda revisar el cambio de valoración por estrellas en el navegador. Indícame la URL y deja el servidor en ejecución.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas de los juegos muestran su valoración sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor que ha iniciado:

   ```plaintext
   Detén el servidor de desarrollo que has iniciado.
   ```

## Abrir y combinar la primera solicitud de incorporación de cambios

¡Ya has creado la función! Es momento de crear una solicitud de incorporación de cambios (PR) para combinar el nuevo código con el proyecto.

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Confirma los cambios revisados de la valoración por estrellas con un mensaje de confirmación adecuado.
   ```

2. Introduce `/pr create`. Cuando crea la solicitud de incorporación de cambios, Copilot CLI envía la confirmación existente y muestra la URL de la solicitud de incorporación de cambios.
3. Abre la solicitud de incorporación de cambios manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la URL mostrada por Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando esté listo, selecciona **Merge pull request** y confirma la combinación.
6. Vuelve al codespace y sal de Copilot CLI con `/exit`.
7. Actualiza tu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y siguientes pasos

¡Enhorabuena! ¡Has entregado tu primer cambio con GitHub Copilot CLI! Concretamente:

- has iniciado una conversación centrada con Copilot en una rama de funcionalidad;
- has indicado al agente que realizara un cambio pequeño en las tarjetas de los juegos;
- has revisado el cambio con `/diff`;
- has ejecutado la aplicación para confirmar la valoración por estrellas en un navegador reenviado;
- has abierto y combinado tu primera solicitud de incorporación de cambios.

A continuación, [partirás de la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para construir una función más amplia.

## Recursos

- [Información sobre GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
