---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es esencial cuando se trabaja con inteligencia artificial generativa. Si una tarea debe realizarse de una manera concreta o si Copilot debe conocer información de fondo, conviene asegurarse de que ese contexto esté disponible. Entre las distintas formas de compartir contexto específico con Copilot destacan los [archivos de instrucciones][instruction-files], que permiten proporcionar indicaciones sobre la generación de código.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot a través de las instrucciones personalizadas del repositorio y los archivos de instrucciones cuyo ámbito se limita a determinadas rutas;
- generarás la primera parte de datos para el filtrado (un ayudante de editoriales) con las instrucciones *actuales*;
- añadirás un nuevo estándar global del repositorio en `.github/copilot-instructions.md`;
- volverás a ejecutar el mismo prompt y observarás cómo el código generado adopta el nuevo estándar;
- confirmarás la actualización de las instrucciones y la parte de filtrado en `main` para que Copilot pueda utilizar las indicaciones actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede apartarse de algunos de los estándares establecidos. Copilot no es determinista. El objetivo de este ejercicio es observar la *tendencia* del cambio de comportamiento después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Como corresponde a una buena empresa de desarrollo, Tailspin Toys dispone de un conjunto de directrices y requisitos para sus prácticas de desarrollo. Entre ellos se incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz de usuario debe utilizar el modo oscuro y tener una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante el uso de archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de programación preferidas, las bibliotecas y los tipos de comentarios que quieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos y tareas.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** solicitud relacionada con el repositorio. Este archivo debe contener información sobre el proyecto: contexto relevante para la mayoría de las solicitudes realizadas a Copilot desde el chat o la CLI. Puede incluir la pila tecnológica utilizada, una descripción general de lo que se está construyendo, prácticas recomendadas y otras indicaciones globales.
- Los archivos `.github/instructions/*.instructions.md` se pueden crear para tareas o tipos de archivo específicos. Puedes utilizarlos para proporcionar directrices para lenguajes concretos, como TypeScript o Astro, o para tareas como crear un componente de interfaz de usuario o un nuevo conjunto de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu entorno de desarrollo integrado, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para las sugerencias de autocompletado o de la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot utilizan tanto los archivos de instrucciones del repositorio como los archivos `*.instructions.md` (con frontmatter `applyTo`) al generar código.
>
> Por último, Copilot [permite utilizar instrucciones basadas en otros estándares][custom-instructions-support], incluidos los archivos AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para gestionar archivos de instrucciones

Un análisis completo sobre cómo crear archivos de instrucciones queda fuera del alcance de este taller. Sin embargo, los ejemplos proporcionados en el proyecto de ejemplo muestran un enfoque representativo. A grandes rasgos:

- Mantén las instrucciones de `copilot-instructions.md` centradas en indicaciones generales del proyecto, como una descripción de lo que se está construyendo, la estructura del proyecto y las normas globales de programación.
- Utiliza los archivos `*.instructions.md` para proporcionar instrucciones específicas para tipos de archivo (pruebas unitarias, componentes de Astro, capa de datos) o tareas concretas.
- Utiliza lenguaje natural. Mantén las indicaciones claras. Proporciona ejemplos de cómo debería tenerse el código y de cómo no debería tenerlo.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma correcta de utilizar la inteligencia artificial. Mediante la experimentación descubrirás qué funciona mejor para tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería disponer de una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, puede que observes que hay archivos para numerosos tipos de tareas, como [actualizaciones de interfaz de usuario][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudarte a generar archivos de instrucciones. Cada entorno ofrece esta función de una manera distinta (por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI); la lección correspondiente al entorno actual lo indicará cuando sea relevante.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio con archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones personalizadas del proyecto

Dedica un momento a leer los archivos de instrucciones con los que se distribuye este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para diversas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto, junto con secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la directriz anidada de **GitHub Actions Workflows**. Estas indicaciones se aplican a cualquier interacción que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y examínala. Observa que contiene instrucciones para archivos de Astro, la capa de datos Drizzle, las pruebas y otros aspectos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` que aparece al principio: establece un glob (relativo a la raíz del repositorio) que determina a qué archivos se aplican las instrucciones. En este caso, cualquier archivo de prueba de TypeScript (por ejemplo, uno que coincida con `**/*.test.ts`) se verá afectado.
5. Observa las instrucciones específicas para crear pruebas unitarias para este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones (como `unit-tests.instructions.md`) y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones más amplios en archivos reutilizables más pequeños y dirigir a Copilot a ejemplos que debe seguir al generar código. Las rutas que aparecen allí son relativas al archivo de instrucciones, no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación en el código. En los siguientes pasos añadirás reglas para los comentarios de documentación TSDoc y los encabezados de comentarios de archivo.

## Crear una rama para los cambios

Sigamos algunas buenas prácticas y creemos una rama para nuestros cambios.

1. Vuelve al codespace del ejercicio anterior.
2. Abre una terminal nueva pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama nueva y cámbiate a ella:

   ```bash
   git checkout -b custom-instructions
   ```

## Utilizar Copilot Chat *antes* de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y la selección del modelo varían en cada ejercicio; los pasos correspondientes los indican cuando resulta necesario.

Para comprobar el impacto de las instrucciones personalizadas, comienza enviando un prompt con el archivo de instrucciones actual. Más adelante, lo actualizarás y volverás a enviar el mismo prompt para observar la diferencia.

1. Cierra las pestañas abiertas del editor de ejercicios anteriores para que Copilot solo tenga el contexto que deseas.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe crearse el ayudante.
3. Selecciona **Agent** en el selector de agentes de la vista de chat para que Copilot pueda aplicar cambios en los archivos.

   ![Captura que muestra el selector de agente en la vista de chat](../../../_images/shared-chat-mode-selector.png)

4. Envía el siguiente prompt:

   ```plaintext
   Crea o actualiza src/lib/publishers.ts con un ayudante de acceso a datos que devuelva una lista de todas las editoriales con su nombre e identificador. Aplica los cambios en los archivos.
   ```

5. Copilot explora el proyecto y aplica cambios en el código, normalmente en el archivo del ayudante y en sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales. Esto procede de las convenciones de capa de datos de `.github/instructions/drizzle.instructions.md` (que se aplica a `src/lib/*.ts`).
7. Observa que el código propuesto **no incluye** comentarios de documentación TSDoc ni un encabezado de comentarios a nivel de archivo.

> [!CAUTION]
> Como Copilot es probabilista, existe la posibilidad de que añada comentarios de documentación aunque no se lo hayas indicado. Si ocurre, no pasa nada: el objetivo sigue siendo observar la mejora de *coherencia* después de actualizar las instrucciones.

## Añadir un nuevo estándar al repositorio

Como se ha indicado anteriormente, `.github/copilot-instructions.md` está diseñado para proporcionar información general del proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación del repositorio estén documentados para mejorar las sugerencias de código.

1. Abre de nuevo `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, que debería encontrarse cerca de la línea 27. Observa cómo documenta los estándares de programación del proyecto, pero que todavía no contiene una regla sobre documentación en el código, motivo por el que el ayudante generado no tenía comentarios de documentación.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes para indicar a Copilot que añada encabezados de comentarios a los archivos y comentarios de documentación TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones se pueden crear a nivel del repositorio (`.github/copilot-instructions.md`) para proporcionar indicaciones globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretos. El archivo del repositorio es el lugar adecuado para estándares globales del proyecto, como la regla sobre comentarios de documentación que acabas de añadir.

## Volver a ejecutar el prompt y observar el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el búfer.
2. Haz clic de nuevo en `src/lib/publishers.ts` para que Copilot se centre en el archivo correcto.
3. Envía el **mismo prompt** que antes:

   ```plaintext
   Crea o actualiza src/lib/publishers.ts con un ayudante de acceso a datos que devuelva una lista de todas las editoriales con su nombre e identificador. Aplica los cambios en los archivos.
   ```

4. Observa que el archivo propuesto comienza ahora con un bloque de comentarios similar a:

   ```typescript
   /**
    * Ayudantes de acceso a datos de editoriales para la plataforma Tailspin Toys Crowd Funding.
    * Proporciona funciones para recuperar información de editoriales desde la base de datos.
    */
   ```

5. Observa que la función propuesta incluye ahora un comentario TSDoc similar a:

   ```typescript
   /**
     * Devuelve una lista de todas las editoriales con su identificador y nombre.
    *
     * @param db - El cliente de base de datos Drizzle.
     * @returns Una promesa que se resuelve en una matriz de objetos de editorial.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique al código real sobre el que se construirá el siguiente ejercicio.

## Confirmar las instrucciones y enviar la rama

Los archivos de instrucciones son como cualquier otro recurso del repositorio: se gestionan mediante el mismo enfoque de control de código fuente que utilizarías con cualquier otro elemento. Vamos a confirmar y enviar la rama a nuestro repositorio.

1. Abre una ventana de terminal nueva pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Desde el terminal, confirma que están presentes la actualización de las instrucciones y los cambios del ayudante ejecutando:

   ```bash
   git status
   ```

3. Desde el terminal, prepara y confirma la actualización de las instrucciones y todos los archivos modificados por Copilot para crear la base del ayudante:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra actualizaciones adicionales de compatibilidad (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Desde el terminal, envía la rama al repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Con la rama enviada, podemos crear una solicitud de incorporación de cambios y vincularla con la incidencia sobre el estándar de documentación del backlog. Podríamos hacerlo manualmente, pero Copilot puede hacerlo en nuestro nombre mediante las herramientas de GitHub que ya están conectadas a tu proyecto. Pediremos a Copilot que encuentre la incidencia, cree la solicitud de incorporación de cambios para cerrarla y que después la combine.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actúa en GitHub en tu nombre. La plantilla del proyecto ya conecta las herramientas de GitHub a tu espacio de trabajo, por lo que no hace falta configurarlas. La primera vez que Copilot utilice una de ellas, VS Code puede pedirte que inicies sesión en GitHub. Sigue las indicaciones para permitirlo. Aprenderás cómo funciona esta conexión (Model Context Protocol) en un ejercicio posterior.

1. Abre Copilot Chat dentro del codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista de Copilot Chat y asegúrate de que esté seleccionado **Agent** en el selector de agentes.
3. Pide a Copilot que encuentre la incidencia relacionada con la actualización de los archivos de instrucciones y cree una solicitud de incorporación de cambios desde la rama actual que describa tanto la actualización de las instrucciones como la nueva base del ayudante de editoriales:

   ```plaintext
   Encuentra la incidencia relacionada con la actualización del archivo de instrucciones. Crea una nueva solicitud de incorporación de cambios desde la rama actual, indica que la solicitud cierra esa incidencia y señala que también hemos añadido la base del ayudante de editoriales para el próximo trabajo de filtrado.
   ```

4. Copilot comenzará a buscar la incidencia y a crear la solicitud de incorporación de cambios.
5. Cuando se te solicite **Allow** para que Copilot realice acciones de GitHub en tu nombre, revisa el comando y selecciona **Allow** si corresponde.
6. Cuando se haya creado la solicitud de incorporación de cambios, pide a Copilot que la combine y vuelva a dejar tu rama en `main` mediante el siguiente prompt:

   ```plaintext
   Combina la solicitud de incorporación de cambios en main. Después vuelve a main localmente y extrae el código más reciente para estar al día.
   ```

7. Cuando se te solicite **Allow** para que Copilot realice acciones de GitHub y ejecute comandos de terminal en tu nombre, revisa el comando y selecciona **Allow** si corresponde.

¡Ya has creado y combinado una solicitud de incorporación de cambios con la ayuda de GitHub Copilot!

## Resumen y siguientes pasos

Has explorado cómo Copilot recoge el contexto de los archivos de instrucciones de este proyecto y, después, has utilizado Copilot Chat en VS Code para:

- enviar un prompt de generación de código y observar qué produce Copilot con las instrucciones *existentes*;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- volver a ejecutar el mismo prompt y observar cómo el código propuesto adopta el nuevo estándar;
- confirmar la actualización de las instrucciones y la base del ayudante en `main` para que el siguiente ejercicio pueda continuar a partir de ellas.

A continuación, pondrás esas instrucciones en práctica en el [modo agente][next-lesson] mientras Copilot añade una nueva función a todo el código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
