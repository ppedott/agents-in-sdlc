---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de inteligencia artificial especializados adaptados a tareas o ámbitos concretos dentro del flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones centradas, prácticas recomendadas, patrones de programación y conocimientos específicos del ámbito que guían su trabajo con mayor eficacia. Los equipos pueden incorporar su experiencia a agentes reutilizables: un agente de accesibilidad que aplique el cumplimiento de [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` de tu proyecto o a nivel global en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos los campos `name` y `description`, seguido de una instrucción Markdown que define el comportamiento, los conocimientos y las indicaciones del agente.

### Comparación entre agentes personalizados y habilidades para agentes

Existe cierta superposición lógica entre los agentes personalizados y las [habilidades para agentes][agent-skills-concept]. Ambos se definen principalmente mediante archivos Markdown e indican a una inteligencia artificial cómo realizar operaciones. La forma más clara de distinguirlos es: un **agente personalizado** es el trabajador y las **habilidades** son sus herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para orquestar habilidades (e incluso otros agentes) mientras realizan su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio siguiendo las directrices de accesibilidad; como parte de esa tarea puede utilizar habilidades como una habilidad de flujo de trabajo para solicitudes de incorporación de cambios o una que ejecuta y gestiona pruebas.

> [!NOTE]
> No existe una única manera «correcta» de crear un agente personalizado. Como ocurre con cualquier elemento de inteligencia artificial, prueba y realiza iteraciones para descubrir qué funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Durante este ejercicio explorarás lo siguiente con los agentes personalizados:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys se compromete a garantizar que su plataforma de financiación colectiva sea accesible para todos los usuarios, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes de los usuarios han puesto de manifiesto que algunas personas encuentran difícil leer el tema oscuro actual debido al insuficiente contraste entre el texto y los colores de fondo. Para resolver esta cuestión de accesibilidad, el equipo de diseño ha solicitado la implementación de un modo de alto contraste que los usuarios puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres asegurarte de que se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

## Revisar el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad para ti. Revisemos su contenido para comprender cómo dirigirá a Copilot.

Vuelve al codespace y revisa el archivo del agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Después, revisa las siguientes secciones, que destacan:
   - Las responsabilidades principales al generar código para un sitio web accesible.
   - Las prácticas recomendadas de accesibilidad.
   - Ejemplos de código para HTML, CSS y JavaScript.
   - Una lista de errores comunes y problemas frecuentes.

## Crear y asignar una incidencia

Mission control es la ubicación central desde la que puedes trabajar con todos los agentes de tu entorno. Puedes asignar tareas al agente en la nube de Copilot, supervisarlas e incluso redirigirlas y proporcionar indicaciones adicionales. Comencemos asignando una tarea para crear el modo de alto contraste a Copilot.

1. Ve a tu repositorio.
2. Selecciona la pestaña de incidencias.
3. Selecciona **New issue** para abrir el cuadro de diálogo de creación de una incidencia nueva.
4. Selecciona **Blank issue** para crear la incidencia nueva.
5. Establece el **Title** como `Add high contrast mode to website`.
6. Establece la **Description** como:

    ```plaintext
    Necesitamos un modo de alto contraste para el sitio. Debe haber un control para activar o desactivar el modo de alto contraste. La configuración debe almacenarse en el almacenamiento local del navegador.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En el lateral derecho, selecciona **Assign to Copilot** para abrir el cuadro de diálogo de asignación.
9. Selecciona **Accessibility agent** en la lista de agentes personalizados.

    ![Captura de la asignación del agente en la nube, con el agente personalizado y Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecciona **Assign**.
11. Copilot comienza a trabajar en la tarea en segundo plano.

## Resumen y siguientes pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes de inteligencia artificial especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes incorporar la experiencia y los estándares de tu equipo a agentes reutilizables que orientan a Copilot para realizar determinados tipos de trabajo con mayor eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

Mientras Copilot trabaja en la implementación del modo de alto contraste, podemos centrar nuestra atención en [supervisar y dirigir la sesión del agente][next-lesson] desde Mission control.

## Recursos

- [Información sobre agentes personalizados][custom-agents]
- [Preparación para utilizar agentes personalizados en tu organización][org-custom-agents]
- [Preparación para utilizar agentes personalizados en tu empresa][enterprise-custom-agents]

---

| [← Lección anterior: Agente en la nube de GitHub Copilot][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
