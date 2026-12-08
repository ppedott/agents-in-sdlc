---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidad. Pediste a Copilot que añadiera documentación al código, que construyera una función de juegos relacionados para que el equipo de diseño pudiera iterar sobre ella y que implementara funciones de accesibilidad, incluidos los controles de modo de alto contraste y modo claro. Exploremos los cambios en el código y, si fuera necesario, proporcionemos comentarios a Copilot para mejorar su trabajo.

### Escenario

Como se ha destacado numerosas veces, los fundamentos del diseño de software y de DevOps no cambian por la incorporación de inteligencia artificial generativa. Siempre debemos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con esa idea en mente, revisemos las sugerencias de GitHub Copilot para crear la documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente en la nube de GitHub Copilot

Dado que el agente en la nube de Copilot realiza sus tareas de forma asincrónica y sin supervisión, se han establecido determinadas restricciones de seguridad para garantizar que todo siga siendo seguro. Estas incluyen:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions, donde crea un entorno separado y efímero en el que trabajar.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de poder ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisar la documentación generada

Comencemos explorando la primera solicitud de incorporación de cambios (PR) generada por el agente en la nube de GitHub Copilot: la que añade documentación al código. Realizarás esta tarea mediante la interfaz estándar de solicitudes de incorporación de cambios de GitHub.com.

> [!NOTE]
> Cuando explores la solicitud de incorporación de cambios, puede que veas una advertencia indicando que GitHub Copilot ha sido bloqueado por un firewall. Esto **es lo esperado**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el firewall del agente en la nube de Copilot][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes de incorporación de cambios.
3. Abre la solicitud de incorporación de cambios cuyo título sea parecido a **Add missing documentation** o tenga una descripción más precisa.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud de incorporación de cambios contendrá la etiqueta **[WIP]**. Si es así, espera a que Copilot termine el trabajo. Puede tardar unos minutos, así que puedes hacer una pausa o reflexionar sobre todo lo que has aprendido hasta ahora.

4. Cuando la solicitud de incorporación de cambios esté preparada, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que incluye los comentarios de documentación TSDoc recién creados y otra documentación. Los cambios exactos variarán.

    Mientras revisas los cambios, busca comentarios de documentación TSDoc, convenciones de TypeScript y encabezados de comentarios. Proceden de los archivos de instrucciones personalizadas que revisaste al comienzo del ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo tenga el aspecto correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que indique que algunos flujos de trabajo están esperando aprobación.
8. Si los flujos de trabajo están esperando aprobación, selecciona **Approve and run workflows**.

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto de la aplicación Astro única deberían pasar. Puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es un proceso unidireccional. También puedes mencionar a Copilot en comentarios, como harías con cualquier otra persona del equipo, dentro de la solicitud de incorporación de cambios o en comentarios asociados a líneas de código. Copilot verá estos comentarios y activará una nueva sesión para abordarlos. Debido a los resultados no deterministas, no podemos proporcionarte un texto prescriptivo sobre qué solicitar. Algunas ideas de cambios que puedes pedir a Copilot:

- Añadir encabezados de comentario al principio de cada archivo de código con una breve descripción de su función.
- Añadir comentarios de documentación TSDoc a los archivos de TypeScript y Astro.
- Crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario en el que solicites un cambio en la documentación generada y menciona a **@copilot**, como harías con cualquier usuario. Utiliza una de las ideas anteriores o otra sugerencia relacionada con la documentación que te gustaría ver en la base de código.
2. Selecciona **View Session** para observar cómo Copilot realiza el trabajo. Fíjate en que Copilot inicia una nueva sesión para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud de incorporación de cambios.

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya completado los cambios, deberías ver una nueva confirmación en la solicitud de incorporación de cambios.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir realizando iteraciones hasta que estés satisfecho. Cuando lo estés, puedes cambiar la solicitud de incorporación de cambios de borrador a lista para revisión y combinarla en la rama principal.

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Volvamos a la solicitud de incorporación de cambios que Copilot generó para resolver la incidencia sobre cómo mostrar juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la solicitud de incorporación de cambios cuyo título sea parecido a **Show related games on the game details page** o tenga una descripción más precisa.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y todo tenga el aspecto correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador que indique que algunos flujos de trabajo están esperando aprobación.
7. Si los flujos de trabajo están esperando aprobación, selecciona **Approve and run workflows**.

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto de la aplicación Astro única deberían pasar. Puede tardar unos minutos.
9. **Opcional:** también puedes cambiar a esta rama en tu codespace para realizar una prueba manual de la función de juegos relacionados. Ve a tu codespace, abre el terminal y ejecuta los siguientes comandos (sustituye `<branch-name>` por el nombre de la rama creada por Copilot, por ejemplo **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

¡Copilot ha creado la función de juegos relacionados! Al igual que antes, puedes trabajar de forma iterativa con el agente en la nube de Copilot para solicitar actualizaciones. Por ejemplo, puedes pedir a Copilot que ajuste cuántos juegos relacionados se muestran o que se asegure de que se añaden encabezados de comentario y comentarios de documentación TSDoc (recuerda que esta tarea se asignó **antes** de actualizar las instrucciones personalizadas). Como antes, puedes realizar estas solicitudes añadiendo un comentario nuevo en la pestaña **Conversation**; Copilot lo verá e iniciará una nueva sesión.

## Revisar las funciones de accesibilidad

Por último, revisemos las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta solicitud de incorporación de cambios debería incluir tanto el modo de alto contraste asignado en el ejercicio 3 como el modo claro solicitado en Mission control en el ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la solicitud de incorporación de cambios cuyo título sea parecido a **Add high contrast mode to website** o tenga una descripción más precisa.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud de incorporación de cambios contendrá la etiqueta **[WIP]**. Si es así, espera a que Copilot termine el trabajo. Puede tardar unos minutos.

4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Revisa la implementación, prestando especial atención a:
   - Los componentes de interfaz de usuario de los controles para cambiar entre modos.
   - El uso de almacenamiento local para conservar las preferencias del usuario.
   - Los cambios de CSS o estilos para los modos de alto contraste y modo claro.
   - Los atributos de accesibilidad (ARIA labels, navegación con teclado, etc.).
   - Cualquier código JavaScript o TypeScript que gestione el cambio de modo.

6. Cuando hayas revisado las actualizaciones y todo tenga el aspecto correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que indique que algunos flujos de trabajo están esperando aprobación.
8. Si los flujos de trabajo están esperando aprobación, selecciona **Approve and run workflows**.

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto de la aplicación Astro única deberían pasar. Puede tardar unos minutos.
10. **Opcional:** puedes cambiar a esta rama en tu codespace para probar manualmente las funciones de accesibilidad. Ve a tu codespace, abre el terminal y ejecuta los siguientes comandos (sustituye `<branch-name>` por el nombre de la rama creada por Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba en el navegador los controles de modo de alto contraste y modo claro para asegurarte de que funcionan como se espera y mantienen la configuración entre recargas de página.

Observa cómo el agente personalizado de accesibilidad ayudó a orientar a Copilot para implementar estas funciones siguiendo las prácticas recomendadas de accesibilidad. Si detectas alguna cuestión o mejora relacionada con la accesibilidad, puedes mencionar a **@copilot** en un comentario para solicitar actualizaciones, igual que hiciste con las solicitudes de incorporación de cambios anteriores.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregarle elementos reales del backlog y dedicar tu atención a otras tareas. Para adquirir este hábito, crea algunas incidencias adicionales en tu repositorio y asígnalas a Copilot. Algunas ideas:

- Crear un formulario de interés para mecenas en la página de detalles del juego.
- Implementar paginación en la lista de juegos.
- Añadir validación de entrada y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el entorno del agente en la nube. A lo largo de estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizadas incluidos con este repositorio** para observar su efecto en el resultado del agente en la nube.
- **Has asignado incidencias al agente en la nube de Copilot** y observado cómo configura su entorno, planifica y ejecuta las tareas de forma asincrónica.
- **Has creado y utilizado un agente personalizado** para la accesibilidad, añadiendo controles de modo de alto contraste y modo claro.
- **Has utilizado la página de agentes de Copilot como Mission control** para supervisar y dirigir la sesión de accesibilidad mientras estaba en curso.
- **Has revisado e iterado sobre las solicitudes de incorporación de cambios del agente en la nube**, mencionando a `@copilot` para solicitar cambios y aprobando flujos de trabajo.

## Revisión y siguientes pasos

Has completado el entorno del agente en la nube. Si quieres seguir explorando, los otros entornos complementan lo que has practicado aquí:

- 🖥️ **[Entorno de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde el entorno de desarrollo integrado.
- 💻 **[Entorno de CLI](../../cli/)**: realiza dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades para agentes, un agente personalizado de control de calidad, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia el agente en la nube.

En tu propio repositorio, prueba las siguientes ideas:

- Asigna al agente en la nube una incidencia de refactorización o de cobertura de pruebas.
- Crea un agente personalizado para otro ámbito.
- Configura `copilot-setup-steps.yml` para una pila tecnológica distinta.

## Recursos

- [GitHub Copilot][github-copilot]
- [Información sobre agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube de Copilot][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube de Copilot][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
