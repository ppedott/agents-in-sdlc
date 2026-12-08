---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las modificaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como persona desarrolladora, el flujo habitual consiste en localizar todos los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se ha omitido, aplicar otra actualización... La lista continúa.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente de Copilot está diseñado para actuar de forma más autónoma en tu entorno de desarrollo integrado. Se comporta de manera similar a una persona desarrolladora: empieza explorando la estructura del proyecto existente, realiza las modificaciones necesarias, ejecuta tareas como las pruebas y corrige automáticamente cualquier error descubierto. Exploremos cómo puedes utilizar el modo agente para incorporar nueva funcionalidad a tu sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y el agente en la nube están diseñados para dos tipos de experiencias diferentes. El modo agente realiza las tareas en tu entorno de desarrollo integrado y permite ciclos de retroalimentación e interacción rápidos. El agente en la nube está diseñado como una pareja de programación que trabaja de forma asincrónica como si fuera un miembro del equipo e interactúa contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar tu proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo agente de GitHub Copilot puede implementar nuevas funciones en la interfaz de usuario y la capa de datos;
- revisar los cambios y las pruebas generados por el modo agente de Copilot antes de incorporarlos a la base de código.

## Escenario

A medida que crece la lista de juegos, quieres permitir a los usuarios filtrar por categoría y editorial. Ya añadiste un ayudante de editoriales en el ejercicio anterior y ahora completarás el resto del trabajo de la capa de datos, la interfaz de usuario y las pruebas con el modo agente de Copilot.

## Ejecutar el sitio web de Tailspin Toys

Antes de realizar cambios, exploremos el sitio web de Tailspin Toys para comprender su funcionamiento actual.

El sitio web es una plataforma de financiación colectiva para juegos de mesa con una temática de desarrollo de software. Permite a los usuarios listar juegos y mostrar información sobre ellos. El sitio es una única aplicación Astro que transforma sus páginas en HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local desde su frontmatter mediante Drizzle ORM: no hay una API de backend independiente ni un framework de interfaz de usuario del lado del cliente. Los ayudantes reutilizables de acceso a datos se encuentran en `src/lib/` y cualquier interactividad se añade mediante una etiqueta Astro `<script>` pequeña y acotada que utiliza API DOM estándar.

### Iniciar el sitio web

Para facilitar la ejecución del sitio web, se proporciona una tarea `npm run dev` que inicia el servidor de desarrollo único de Astro. Puedes ejecutarla en tu GitHub Codespace con los siguientes pasos:

1. Vuelve al codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre una ventana de terminal nueva dentro del codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama nueva y cámbiate a ella para realizar el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el siguiente comando para iniciar el sitio web:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, deberías ver un banner con la URL, similar al siguiente:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si se abre un cuadro de diálogo solicitándote que abras una ventana del navegador para `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Abre el sitio web manteniendo pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> Cuando utilizas un codespace, al seleccionar un enlace a la URL local desde el terminal del codespace se te redirigirá automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Se trata de un túnel privado a tu codespace, que ahora hospeda el servidor web.

### Explorar el sitio web

Cuando el sitio web esté en ejecución, podrás explorar su funcionalidad. Las funciones principales son:

- **Home Page**: muestra una lista de juegos de mesa con sus títulos, imágenes y descripciones.
- **Game Details Page**: al seleccionar un juego, se abrirá una página de detalles con más información sobre el juego, incluidos su título, descripción, editorial y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y la selección del modelo varían en cada ejercicio; los pasos correspondientes los indican cuando resulta necesario.

La implementación inicial del sitio web funciona, pero queremos mejorarla añadiendo nuevas capacidades. Comencemos revisando el backlog. Cuando configuraste el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias; pide a GitHub Copilot que te muestre esos elementos.

1. Selecciona **Agent** en el selector de agentes de la vista de chat. El agente **Agent** planifica e implementa cambios en varios archivos de forma autónoma, ejecuta comandos de terminal e invoca herramientas.

   ![Captura que muestra el selector de agente en la vista de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Las personas responsables de este taller no indican ninguna preferencia por un modelo concreto. Para construir este taller utilizamos Claude Sonnet 4.5 y, por ello, lo hemos incluido en las instrucciones. Esperamos que las sugerencias de código que recibas sean suficientemente coherentes para garantizar una buena experiencia. Sin embargo, como los modelos de lenguaje grandes son probabilistas, es posible que observes que las sugerencias recibidas difieren de las indicadas en el taller. Esto es completamente normal y esperado.

> [!NOTE]
> Debido al carácter probabilista de los modelos de lenguaje grandes, Copilot puede utilizar un comando MCP distinto, pero debería seguir pudiendo completar la tarea.

3. Pregunta a Copilot por el backlog de incidencias enviándole el siguiente prompt:

   ```plaintext
   Muéstrame los elementos del backlog de mi repositorio de GitHub. Ayúdame a priorizarlos según cuáles serán más útiles para la persona usuaria.
   ```

4. Selecciona **Continue** para ejecutar el comando y listar todas las incidencias.
5. Revisa la lista de incidencias generada.

Observa cómo Copilot ha priorizado los elementos por ti, basándose en los que considera más útiles para las personas usuarias.

## Revisar los archivos de instrucciones

Antes de poner en marcha al agente para que genere el código, es un buen momento para revisar el archivo de instrucciones que utilizarás para proporcionar contexto a Copilot sobre su trabajo. Vas a utilizar el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contiene contexto sobre cómo añadir funcionalidad al sitio web.

1. En el codespace, ve a `.github/instructions/ui.instructions.md`.
2. Observa la directriz general sobre cómo abordar la incorporación de funcionalidad. Esta incluye:
   - una visión general de la arquitectura;
   - principios de diseño de componentes, capacidad de prueba y accesibilidad;
   - enlaces a archivos de instrucciones específicos para varios tipos de archivo, incluidos:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Los archivos de instrucciones permiten hacer referencia tanto a otros archivos de instrucciones como a archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Esto permite reutilizar instrucciones, descomponer conjuntos complejos en partes más pequeñas y proporcionar ejemplos y plantillas.

## Implementar la funcionalidad de filtrado

Para completar el filtrado será necesario realizar al menos tres modificaciones independientes en la aplicación:

- añadir o perfeccionar la lógica de filtrado restante en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento de filtrado;
- actualizar la página de listado de juegos para incorporar la interfaz de usuario de filtrado.

Además, las pruebas deben ejecutarse y pasar antes de combinar todo en la base de código. ¡El modo agente de Copilot puede realizar estas tareas por ti! Añadamos la funcionalidad.

1. Puedes continuar en la conversación actual con Copilot o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Captura que muestra un ejemplo de selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Asegúrate de que **Agent** siga seleccionado en el selector de agentes de la vista de chat.

   ![Captura que muestra el selector de agente en la vista de chat](../../../_images/shared-chat-mode-selector.png)

4. Asegúrate de que **Claude Sonnet 4.5** siga seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad basándose en la incidencia relacionada del backlog mediante el siguiente prompt:

   ```plaintext
   Actualiza el sitio para incluir el filtrado por editorial y categoría según los requisitos de la incidencia relacionada de GitHub del backlog. Ya existe un ayudante de editoriales del ejercicio anterior, así que conserva y perfecciona ese trabajo según sea necesario mientras completas la capa de datos, la interfaz de usuario y las pruebas restantes. Asegúrate de que todas las pruebas pasen antes de terminar. El servidor ya está en ejecución, así que no hace falta iniciarlo.
   ```

6. Observa cómo Copilot comienza explorando el proyecto y localizando los archivos asociados con la funcionalidad deseada. Deberías verlo localizar tanto los ayudantes de la capa de datos como la interfaz de usuario y las pruebas. Después, empezará a modificar los archivos y a ejecutar las pruebas.

   ![Captura que muestra a Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Observarás que Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar unos minutos, según la complejidad de la tarea y la base de código. Durante ese proceso, es posible que aparezcan los botones **Keep** y **Undo** en el editor de código. Cuando Copilot termine, tendrás opciones **Keep** o **Undo** para todos los cambios, por lo que no necesitas seleccionarlas mientras el trabajo esté en curso.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura que muestra un cuadro de diálogo en el panel de Copilot Chat que pide al usuario confirmar que acepta ejecutar las pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Es posible que experimentes pausas y que veas que algunas pruebas fallan durante el proceso. ¡No pasa nada! Copilot alternará entre generación de código y pruebas hasta completar la tarea y no detectar errores.

   ![Captura que muestra una sesión de chat completa con el modo agente de Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o cualquier otra herramienta de inteligencia artificial.

10. Vuelve al navegador con el sitio web en ejecución. ¡Explora la nueva funcionalidad!
11. Cuando hayas confirmado que todo funciona y revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y siguientes pasos

¡Enhorabuena! En este ejercicio hemos explorado cómo utilizar el modo agente de GitHub Copilot para añadir nuevas capacidades al sitio web de Tailspin Toys. Hemos aprendido cómo:

- el modo agente de GitHub Copilot puede implementar nuevas funciones en la interfaz de usuario y la capa de datos;
- el modo agente de Copilot puede explorar tu proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- revisar los cambios y las pruebas generados por el modo agente de Copilot antes de incorporarlos a la base de código.

Ahora [probaremos la funcionalidad con el servidor MCP de Playwright][next-lesson] y abriremos una solicitud de incorporación de cambios.

### Ejercicio opcional de exploración: implementar paginación

A medida que crece la lista de juegos será necesario habilitar la paginación. Utilizando las habilidades aprendidas en este ejercicio, pide a Copilot que actualice el sitio para implementar la paginación. Algunas cuestiones que debes tener en cuenta al respecto:

- sigue las prácticas recomendadas existentes, incluido el uso de los archivos de instrucciones;
- decide cómo quieres implementar la paginación y si quieres permitir que el usuario seleccione el tamaño de página o que este esté codificado de forma fija;
- al crear el prompt, proporciona a Copilot las indicaciones necesarias para crear la implementación que deseas;
- puede que tengas que realizar iteraciones con GitHub Copilot, solicitar cambios y proporcionar contexto. ¡Este es el flujo habitual al trabajar con Copilot!

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
