---
title: "Ejercicio 1 - Instrucciones personalizadas (Agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es esencial cuando se trabaja con inteligencia artificial generativa. Si una tarea debe realizarse de una manera concreta o si Copilot debe conocer información de fondo, conviene asegurarse de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esas indicaciones, de modo que Copilot comprenda no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio, podrás:

- explorar cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot a través de las instrucciones personalizadas del repositorio y los archivos de instrucciones cuyo ámbito se limita a determinadas rutas,
- añadir un nuevo estándar para todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los entornos de VS Code y CLI, aquí no ejecutarás un prompt de comparación *antes/después*: el agente en la nube de Copilot funciona de forma asincrónica en las incidencias de GitHub, por lo que el impacto es más difícil de demostrar en tiempo real mediante una comparación directa. Verás la influencia del archivo de instrucciones más adelante en este entorno, al revisar las solicitudes de incorporación de cambios que produce el agente en la nube.

## Archivos de instrucciones

### Escenario

Como corresponde a una buena empresa de desarrollo, Tailspin Toys dispone de un conjunto de directrices y requisitos para sus prácticas de desarrollo. Entre ellos se incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz de usuario debe usar el modo oscuro y tener una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante el uso de archivos de instrucciones te asegurarás de que Copilot tenga la información correcta para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta es una función potente que puede ayudarte a orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de programación preferidas, las bibliotecas que utilizas e incluso los tipos de comentarios que quieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos y tareas.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** solicitud relacionada con el repositorio. Este archivo debe contener información sobre el proyecto: contexto relevante para la mayoría de las solicitudes realizadas a Copilot desde el chat o la CLI. Puede incluir la pila tecnológica utilizada, una descripción general de lo que se está construyendo, las prácticas recomendadas y otras indicaciones globales.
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
- Utiliza los archivos `*.instructions.md` para proporcionar instrucciones específicas para tipos de archivo (pruebas unitarias, componentes de Astro, capa de datos) o para tareas concretas.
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

## Añadir un nuevo estándar al repositorio

El siguiente paso es la única edición que realizarás aquí: añade una regla global al proyecto que indique que la documentación debe incluirse en el código mediante comentarios de documentación TSDoc y un encabezado de comentarios a nivel de archivo. El agente en la nube recogerá esta indicación al trabajar en las incidencias que asignarás posteriormente en este entorno.

Antes de editar, configura una rama en la que trabajar (el agente en la nube leerá las instrucciones desde la rama a la que vaya dirigida la incidencia, pero de todos modos harás las modificaciones con un historial limpio):

1. Desde el terminal del codespace, crea una rama nueva y cámbiate a ella:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## Confirmar, enviar y combinar la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones desde la rama a la que se dirige la incidencia. Al asignar una incidencia a Copilot en el siguiente ejercicio, Copilot creará una rama a partir de `main`, por lo que los cambios en las instrucciones deben llegar a `main` para que el agente en la nube pueda utilizarlos.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar los cambios directamente en `main`. El paso con la rama se incluye para que el taller refleje la manera de trabajar en un proyecto real.

## Resumen y siguientes pasos

Has explorado cómo Copilot recoge el contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás este estándar aplicado en las solicitudes de incorporación de cambios que el agente en la nube genere durante el resto de este entorno.

A continuación, [asignarás tu primera incidencia al agente en la nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
