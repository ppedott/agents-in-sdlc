---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente haya muy pocas organizaciones, si alguna, que no tengan problemas con la deuda técnica. Puede tratarse de incidencias de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funciones que llevan mucho tiempo esperando en el backlog porque simplemente no había tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de manera autónoma. Cuando el agente termina su trabajo, genera una solicitud de incorporación de cambios en borrador lista para que la revise una persona desarrolladora. Esto permite descargar tareas tediosas, acelerar el proceso de desarrollo y liberar a las personas desarrolladoras para que se concentren en aspectos de mayor alcance.

Explorarás lo siguiente con el agente en la nube de Copilot:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- la importancia de definir las incidencias con un alcance claro;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene algo de deuda técnica que le gustaría resolver. Los contratistas que inicialmente crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado, y, para ser claros, no existe prácticamente ninguna. Como primer paso, quieren que se añadan comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño está preparado para mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre juegos relacionados, es decir, otros títulos de la misma categoría, para que las personas puedan seguir navegando. Todavía no necesitan una implementación pulida; solo quieren algo que puedan utilizar para realizar pruebas de aceptación de la experiencia de usuario. Esta tarea es actualmente un bloqueo, pero existen otras incidencias con mayor prioridad en este momento.

Ambos son ejemplos de tareas que pueden quedar rápidamente relegadas y son adecuadas para asignarlas al agente en la nube de Copilot. El agente en la nube de Copilot podrá trabajar en ellas de forma asincrónica, permitiendo que la persona desarrolladora se dedique a otras tareas y vuelva más tarde para revisar el trabajo de Copilot y asegurarse de que todo sea lo esperado.

## Presentación del agente en la nube de GitHub Copilot

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma muy similar a cómo lo haría una persona desarrolladora. Y, al igual que al trabajar con una persona desarrolladora, esto puede hacerse de varias maneras, por ejemplo, [asignando una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Una vez asignada, Copilot crea una solicitud de incorporación de cambios en borrador para hacer seguimiento de su progreso, configura un entorno y comienza a trabajar en la tarea. Puedes consultar la sesión de Copilot mientras esté en curso o una vez finalizada. Cuando tenga una solución preparada para su revisión, te mencionará en la solicitud de incorporación de cambios.

## La importancia de las instrucciones con un alcance adecuado

No hay magia en GitHub Copilot: no puedes saltarte el razonamiento. Incluso las operaciones que parecen sencillas pueden tener complejidad una vez que se profundiza en ellas, así que [define el alcance de las tareas para el agente en la nube de Copilot con cuidado][cloud-agent-best-practices]. Trátalo como a una pareja de programación con inteligencia artificial: trabaja por fases, aprende, experimenta y adáptate sobre la marcha. Los fundamentos del desarrollo de software no cambian por el uso de inteligencia artificial generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores han presentado las instrucciones personalizadas y la manera en que orientan a Copilot. Si ya has realizado la práctica de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente en la nube de Copilot, revisa en modo solo lectura los archivos de instrucciones incluidos en este repositorio para observar su efecto más adelante.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno en ejecución:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre las convenciones de TypeScript y los comentarios de documentación TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignarás la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa en la solicitud de incorporación de cambios resultante los comentarios de documentación TSDoc, las convenciones de TypeScript y los encabezados de comentarios. Los volveremos a mencionar al revisar las solicitudes de incorporación de cambios en un ejercicio posterior.

## Configurar el entorno de desarrollo del agente en la nube de Copilot

La creación de código, independientemente de quién participe, suele requerir un entorno específico y la ejecución de algunos scripts de configuración para garantizar que todo esté preparado. Esto también es válido al asignar tareas a Copilot, que realiza las tareas de una manera similar a la de un ingeniero de software.

El agente en la nube utiliza [GitHub Actions][github-actions] como entorno para su trabajo. Puedes personalizar este entorno creando un [flujo de trabajo de configuración especial][setup-workflow], definido en el archivo `.github/workflows/copilot-setup-steps.yml`, que se ejecutará antes de que comiencen las tareas. Esto permite proporcionar acceso a las herramientas de desarrollo y las dependencias necesarias. El flujo ya ha sido preconfigurado para este laboratorio, lo que facilita el desarrollo y permite esta actividad de aprendizaje. Garantiza que Copilot tenga acceso a Node.js, las dependencias del proyecto, los archivos binarios de navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

# Permite ejecutar los pasos de configuración desde la pestaña Actions del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para tus pasos. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Si necesitas clonar el repositorio como parte de los pasos de configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo haces, Copilot clonará el repositorio automáticamente después de completar los pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación (ahora la aplicación completa utiliza Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos de ejemplo en la base de datos SQLite local para que las compilaciones y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

Tiene el aspecto de cualquier otro archivo de flujo de trabajo de GitHub, pero cuenta con algunos elementos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. GitHub Actions ejecuta este trabajo antes de que Copilot comience a trabajar en la solicitud de incorporación de cambios.
- Observa el desencadenador `workflow_dispatch`, que permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** del repositorio. Esto resulta útil para comprobar que el flujo de trabajo se ejecuta correctamente en lugar de esperar a que lo haga Copilot.

## Añadir documentación

Aunque todos comprendemos la importancia de la documentación, la mayoría de los proyectos tienen información obsoleta o carecen de ella por completo. Este tipo de deuda técnica suele quedar sin abordar, lo que reduce la productividad y dificulta el mantenimiento de la base de código o la incorporación de nuevas personas al equipo. Por suerte, Copilot destaca en la creación de documentación y esta es una incidencia perfecta para asignarla al agente en la nube de Copilot. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio posterior volverás para revisar su trabajo.

1. Ve a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de una incidencia nueva.
4. Selecciona **Blank issue** para crear la incidencia nueva.
5. Establece el **Title** como `Code lacks documentation`.
6. Establece la **Description** como:

    ```plaintext
    Nuestra organización exige que las funciones y los métodos incluyan comentarios de documentación TSDoc cuando sean útiles. Por desgracia, las actualizaciones recientes no han seguido este estándar. Necesitamos actualizar el código existente para garantizar que se incluyan comentarios de documentación cuando aclaren el comportamiento.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En el lateral derecho, selecciona **Assign to Copilot** para abrir el cuadro de diálogo de asignación.

  ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

  ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién generada (PR), cuyo título será algo similar a `[WIP]: Code lacks documentation`. Si no aparece una nueva solicitud de incorporación de cambios en la lista, espera uno o dos minutos y actualiza la ventana del navegador.
12. Al cabo de unos minutos, deberías ver que Copilot ha creado una lista de tareas pendientes.

> [!NOTE]
> Puede pasar varios minutos hasta que aparezca la lista de tareas pendientes de Copilot en la solicitud de incorporación de cambios. Copilot está creando su entorno (ejecutando el flujo de trabajo mencionado anteriormente), analizando el proyecto y determinando el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate hacia abajo por la línea temporal de la solicitud de incorporación de cambios y deberías ver una actualización indicando que Copilot ha comenzado a trabajar en la incidencia.
15. Selecciona el botón **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y ver cómo Copilot resuelve el problema. Esto incluye explorar el código y comprender su estado, hacer una pausa para pensar y decidir el plan adecuado y crear código.

Este proceso puede tardar varios minutos. Uno de los objetivos principales del agente en la nube de Copilot es permitirle realizar tareas de forma asincrónica, liberándonos para centrarnos en otras labores. Aprovecharemos esa función asignando otra tarea al agente en la nube de Copilot y, mientras tanto, dedicaremos nuestra atención a escribir código para añadir funciones a la aplicación.

## Añadir una sección de juegos relacionados a la página de detalles del juego

Como se ha destacado, una de las grandes ventajas del agente en la nube de GitHub Copilot es la capacidad de dividir el trabajo: puedes concentrarte en un conjunto de tareas mientras él se ocupa de otro. Aunque añadir una sección de juegos relacionados para el equipo de diseño no tardaría necesariamente mucho, seguiría siendo tiempo que podría utilizarse en otras tareas. ¡Asignémosla al agente en la nube de Copilot!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de una incidencia nueva.
4. Selecciona **Blank issue** para utilizar la plantilla en blanco.
5. Establece el **Title** como: `Show related games on the game details page`
6. Establece la **Description** como:

    ```markdown
    Queremos ayudar a las personas a descubrir más juegos mostrando títulos relacionados en la página de detalles de cada juego. El equipo de diseño quiere explorar la experiencia de usuario y realizar pruebas de aceptación. Nuestros requisitos son:

   - Añadir un ayudante de acceso a datos en `src/lib/` que devuelva otros juegos de la misma categoría que un juego determinado, excluyendo ese juego
   - Mostrar una sección «Related games» en la página de detalles del juego que utilice el ayudante
   - Gestionar el caso en que un juego no tenga juegos relacionados
   - Crear pruebas unitarias para el nuevo ayudante
   - Antes de crear la solicitud de incorporación de cambios, asegurarse de que todas las pruebas pasan
   ```

7. Selecciona **Create** para crear la incidencia.
8. En el lateral derecho, selecciona **Assign to Copilot** para abrir el cuadro de diálogo de asignación.

  ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver un conjunto de 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

¡Copilot está trabajando diligentemente en tu segunda solicitud! El agente en la nube de Copilot funciona de manera similar a un ingeniero de software, así que no necesitas supervisarlo activamente, sino revisar el trabajo cuando haya terminado. Centremos nuestra atención en la creación y el uso de agentes personalizados.

## Resumen y siguientes pasos

Esta lección ha explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las realice de forma asincrónica. Puedes utilizar Copilot para abordar deuda técnica, crear nuevas funciones o migrar código de un framework a otro.

Has explorado estos conceptos:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- la importancia de definir las incidencias con un alcance claro;
- asignar incidencias a Copilot.

Mientras el agente en la nube trabaja diligentemente en segundo plano, ahora podemos centrar nuestra atención en crear y utilizar agentes personalizados. [El agente en la nube de Copilot también puede utilizar servidores MCP][cloud-agent-mcp] y tiene disponibles las instrucciones personalizadas que hemos explorado en módulos anteriores.

## Recursos

- [Información sobre el agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de trabajo de configuración del agente en la nube de Copilot][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
