---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de inteligencia artificial especializados adaptados a tareas o ámbitos concretos dentro del flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones centradas, prácticas recomendadas, patrones de programación y conocimientos específicos del ámbito que le ayudarán a realizar determinados tipos de trabajo con mayor eficacia. Los equipos pueden incorporar su experiencia a agentes reutilizables: un agente de accesibilidad que aplique el cumplimiento de [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` de tu proyecto o a nivel global en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos los campos `name` y `description`, seguido de una instrucción Markdown que define el comportamiento, los conocimientos y las indicaciones del agente.

### Comparación entre agentes personalizados y habilidades para agentes

Existe cierta superposición lógica entre los agentes personalizados y las [habilidades para agentes][agent-skills-concept]. Ambos se definen principalmente mediante archivos Markdown e indican a una inteligencia artificial cómo realizar operaciones. La forma más clara de distinguirlos es: un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para orquestar habilidades (e incluso otros agentes) como parte de su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio siguiendo las directrices de accesibilidad; como parte de ese trabajo podría utilizar habilidades como una habilidad de flujo de trabajo para solicitudes de incorporación de cambios o una que ejecuta y gestiona pruebas.

> [!NOTE]
> No existe una única manera «correcta» de crear un agente personalizado. Como ocurre con cualquier elemento de inteligencia artificial, prueba y realiza iteraciones para descubrir qué funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys se compromete a garantizar que su plataforma de financiación colectiva sea accesible para todos los usuarios, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes de los usuarios han puesto de manifiesto que algunas personas encuentran difícil leer el tema oscuro actual debido al insuficiente contraste entre el texto y los colores de fondo. Para resolver esta cuestión de accesibilidad, el equipo de diseño ha solicitado la implementación de un modo de alto contraste que los usuarios puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres asegurarte de que se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- utilizarás el agente de accesibilidad en Copilot Chat para implementar un modo de alto contraste.

## Revisar el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad para ti. Revisemos su contenido para comprender cómo dirigirá a Copilot.

Vuelve al codespace, abre un terminal y cambia a una rama nueva creada a partir de `main` para el trabajo de accesibilidad (mantendrás separada la solicitud de incorporación de cambios de filtrado del ejercicio 3):

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Después, revisa las siguientes secciones, que destacan:
   - Las responsabilidades principales al generar código para un sitio web accesible.
   - Las prácticas recomendadas de accesibilidad.
   - Ejemplos de código para HTML, CSS y JavaScript.
   - Una lista de errores comunes y problemas frecuentes.

## Utilizar el agente personalizado en Copilot Chat

VS Code muestra todos los agentes personalizados definidos en `.github/agents` en el selector de agentes situado en la parte inferior de la vista de Copilot Chat. Puedes seleccionar un agente personalizado para limitar una sesión de chat a las instrucciones y herramientas de ese agente.

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y la selección del modelo varían en cada ejercicio; los pasos correspondientes los indican cuando resulta necesario.

1. Selecciona **Agent** en el selector de agentes de la vista de chat si todavía no está seleccionado.

   ![Captura que muestra el selector de agente en la vista de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona el selector de agentes en la parte inferior de la vista de chat (muestra el agente activo; de forma predeterminada, es **default**).
3. Selecciona **Accessibility agent** en la lista de agentes disponibles.
4. Envía el siguiente prompt al agente de accesibilidad:

    ```plaintext
    Añade un modo de alto contraste al sitio. Debe haber un control que permita a la persona usuaria activar o desactivar el alto contraste y la configuración debe mantenerse al recargar la página mediante el almacenamiento local del navegador.
    ```

5. Copilot Chat comenzará a trabajar: explorará la base de código, propondrá cambios y aplicará modificaciones a los archivos del proyecto. Cada modificación aparecerá en línea en el chat junto con la ruta del archivo y una comparación que podrás revisar.
6. A medida que se apliquen las modificaciones, el indicador **Files changed** se actualizará para mostrar el conjunto de trabajo que el agente ha modificado.

> [!NOTE]
> Este proceso probablemente tardará unos minutos. Copilot está realizando cambios reales en tu repositorio: editará archivos existentes, como los componentes de Astro, las hojas de estilos y las pruebas relacionadas.

Revisarás y dirigirás este trabajo en curso en el siguiente ejercicio.

## Resumen y siguientes pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes de inteligencia artificial especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes incorporar la experiencia y los estándares de tu equipo a agentes reutilizables que orientan a Copilot para realizar determinados tipos de trabajo con mayor eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo utilizar un agente personalizado en el modo agente de Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson]: revisarás los cambios a medida que se producen y añadirás un control de modo claro a la misma sesión.

## Recursos

- [Información sobre agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu entorno de desarrollo integrado][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la funcionalidad con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
