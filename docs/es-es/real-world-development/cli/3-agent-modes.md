---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para construir el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una pequeña función al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para adaptarse al flujo existente de una organización y así garantiza que creemos las cosas adecuadas de la manera correcta. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo dirigido por agentes: comenzarás con una incidencia para generar una nueva función, comprobarás que el código sea válido, que la función se comporte como se espera y que finalmente pueda combinarse correctamente con el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y la misma rama mientras avanzas por el flujo de trabajo de la función. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivos en los que trabajas, pero aquí tomaremos un atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección:

- iniciarás una conversación nueva de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la nueva función con el modo Autopilot;
- revisarás el código;
- validarás la función manualmente en un navegador reenviado.

Mientras continúas con esta función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación mediante MCP, crearás un agente de control de calidad y abrirás la solicitud de incorporación de cambios de la función.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan limitar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero detalles como la combinación de categorías requieren ponerse de acuerdo antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Incorporar agentes de programación con inteligencia artificial a tu flujo de desarrollo no modifica los fundamentos. ¡Si acaso, los hace aún más importantes! La mayoría de las personas desarrolladoras siguen un flujo similar a este:

1. Empezar con una incidencia registrada que describa lo que hay que hacer.
2. Crear un plan de lo que hay que construir.
3. Construir y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando el código haya sido revisado y el proceso de integración continua haya terminado correctamente, combinar el código.

> [!NOTE]
> Según tu equipo y organización, los detalles exactos pueden variar, pero la mayoría serán una variante del esquema anterior.

Al seguir este enfoque estándar, te aseguras de que el código generado por inteligencia artificial cumple los requisitos establecidos y pasa el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tu respuesta antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y realiza iteraciones hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y utiliza después Autopilot para implementarlo.

## Empezar desde la incidencia

Antes de iniciar el trabajo de filtrado, vuelve al codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve al codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la solicitud de incorporación de cambios de valoración por estrellas está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las teclas de dirección para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y vuelve a la pestaña **Session**.

Observa cómo el prompt comienza ahora por `#7` (o un número similar). El símbolo `#` permite incorporar al contexto una incidencia o solicitud de incorporación de cambios (PR) de GitHub.

## Planificar la función de filtrado

La planificación te permite definir el enfoque que se utilizará para implementar una función o realizar tareas antes de entregarla a Copilot. Siempre es una buena idea dedicar un poco de tiempo a planificar cualquier trabajo complejo. Cambiemos al modo Plan y pidamos a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado debajo del prompt muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce el siguiente prompt:

   ```plaintext
   Crea un plan para implementar esta función.
   ```

¡Copilot empieza a crear el plan! Primero explorará el proyecto y después determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre el funcionamiento de las capacidades de filtrado. Responde según tus preferencias. ¡Aquí no hay respuestas incorrectas!
4. Cuando el plan esté terminado, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliar el plan.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprobar Autopilot

Ahora que el plan está escrito y revisado, ¡es el momento de implementarlo! Dejemos que Copilot haga su trabajo con Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta considerar que está resuelto.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en la versión que tengas instalada.
2. Confirma que el indicador de modo situado debajo del prompt muestra **Autopilot**.
3. Observa cómo Copilot realiza iteraciones sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias faltantes o de un conflicto de puerto, resuelve el problema de configuración antes de considerar las comprobaciones completas.

## Revisar y verificar la implementación

Una vez generado el código, hay que revisarlo antes de combinarlo, igual que cualquier otro código. Revisemos el código y ejecutemos el sitio para asegurarnos de que todo sea correcto.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de comparación.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva cualquier fallo.

## Explorar la nueva funcionalidad

De acuerdo, el código parece correcto, pero ¿funciona? Iniciemos la aplicación como antes y abramos el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Inicia la aplicación para que pueda probar la función de filtrado en el navegador. Indícame la URL y deja el servidor en ejecución.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editorial y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve al codespace y pide a Copilot que detenga el servidor de desarrollo que ha iniciado.

## Resumen y siguientes pasos

Has utilizado distintos modos de conversación para construir y revisar una función. En esta lección:

- has iniciado una conversación nueva de Copilot desde una incidencia de GitHub;
- has definido los requisitos en el modo Plan;
- has implementado la nueva función con el modo Autopilot;
- has revisado el código;
- has validado la función manualmente en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código para garantizar que sigue las prácticas documentadas, [utilizando instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
