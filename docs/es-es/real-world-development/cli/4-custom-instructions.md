---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es esencial cuando se trabaja con inteligencia artificial generativa. Si una tarea debe realizarse de una manera concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino *cómo* debe estructurarse. Ahora que ya has creado el filtrado, explorarás las instrucciones utilizadas por Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo las instrucciones del repositorio y los archivos de instrucciones cuyo ámbito se limita a determinadas rutas llegan al agente;
- actualizarás el archivo de instrucciones para garantizar que se sigan los estándares de programación;
- comprobarás el efecto de los archivos de instrucciones en el código.

## Escenario

Como corresponde a una buena empresa de desarrollo, Tailspin Toys dispone de un conjunto de directrices y requisitos para sus prácticas de desarrollo. Entre ellos se incluyen:

- Los comentarios deben explicar la intención y las decisiones no evidentes, en lugar de repetir el código.
- Las funciones exportadas de `db/` y `src/lib/` deben documentar su propósito, parámetros y valores de retorno con TSDoc/JSDoc, incluido un argumento `db` inyectable cuando exista.
- Los componentes reutilizables de Astro deben documentar sus contratos `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las directrices existentes de formato y lint.

Mediante el uso de archivos de instrucciones te asegurarás de que Copilot tenga la información correcta para realizar las tareas conforme a las prácticas destacadas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de programación preferidas, las bibliotecas que utilizas e incluso los tipos de comentarios que quieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos y tareas.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** solicitud relacionada con el repositorio. Este archivo debe contener información general del proyecto relevante para la mayoría de las solicitudes.
- Los archivos `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretos.

> [!NOTE]
> Los formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de utilizar un formato concreto.

## Explorar los archivos de instrucciones personalizadas de este proyecto

Para ayudarte a empezar, ya se ha incluido un conjunto de archivos de instrucciones con el proyecto inicial. Exploremos lo que ya existe antes de realizar cambios y comprobar el efecto.

1. Vuelve al codespace.
2. En el editor de Codespaces, no en el terminal, abre `.github/copilot-instructions.md`.
3. Explora el archivo y observa la breve descripción del proyecto y sus directrices de programación. Estas instrucciones se aplican a todas las interacciones con Copilot en este repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Observa que hay instrucciones para archivos de Astro, la capa de datos Drizzle, las pruebas y otros aspectos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` que aparece al principio: establece un glob que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones amplios en archivos reutilizables más pequeños y dirigir a Copilot a ejemplos que debe seguir.

## Actualizar los archivos de instrucciones para ajustar las directrices del equipo

Aunque los archivos existentes son un buen comienzo, todavía queda una laguna. Modifiquemos el archivo principal `copilot-instructions.md` para garantizar que se añadan comentarios TSDoc al nuevo código TypeScript generado.

1. En `.github/copilot-instructions.md`, localiza la sección titulada **Code formatting guidance**, que debería encontrarse alrededor de la línea 35.
2. Añade lo siguiente como último punto:

   ```markdown
   - Todo el TypeScript nuevo debe contener comentarios TSDoc con fines de documentación.
   ```

¡El archivo se guardará automáticamente!

## Utilizar las directrices actualizadas

Copilot CLI carga las instrucciones del repositorio cuando comienza una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación de filtrado y reanúdala para que Copilot empiece con las nuevas directrices sin perder el contexto de la función.

1. Si la conversación de filtrado todavía está abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se te solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` está activada.
3. Pide a Copilot que aplique las directrices actualizadas:

   ```plaintext
   Acabamos de actualizar nuestras instrucciones y directrices de código. ¿Puedes actualizar el código que generaste para que coincida con esas directrices?
   ```

4. Introduce `/diff` y lee los archivos TypeScript modificados. Observa los nuevos comentarios TSDoc y confirma que explican el código con precisión.

## Resumen y siguientes pasos

Has explorado cómo Copilot CLI recoge el contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu función. Concretamente:

- has explorado cómo las instrucciones del repositorio y los archivos de instrucciones cuyo ámbito se limita a determinadas rutas llegan al agente;
- has actualizado el archivo de instrucciones para garantizar que se sigan los estándares de programación;
- has comprobado el efecto de los archivos de instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para garantizar que el lint y las pruebas se ejecuten de forma coherente.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad de instrucciones personalizadas][custom-instructions-support]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
