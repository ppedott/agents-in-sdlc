---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección:

- explorarás cómo trabaja un agente personalizado con instrucciones, habilidades y herramientas MCP;
- crearás e inspeccionarás un perfil reutilizable de control de calidad;
- seleccionarás el agente de control de calidad y revisarás sus resultados frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere una revisión coherente de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento en el navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar ese proceso de control de calidad y proporcionar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. Para este taller, definirás un rol de control de calidad en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones que has utilizado tienen funciones distintas. Las instrucciones del repositorio describen los estándares del equipo. La habilidad `quality-checks` agrupa comprobaciones repetibles. Playwright MCP proporciona herramientas de navegador. El perfil de control de calidad indica a Copilot cómo utilizar esas capacidades para evaluar los requisitos y comunicar los resultados. No las sustituye ni requiere otra conversación.

## Crear el perfil de control de calidad

Antes de abrir la solicitud de incorporación de cambios de la función, pedirás a Copilot que cree un perfil reutilizable de control de calidad. El perfil definirá tanto las comprobaciones que realizará el control de calidad como los límites que debe respetar.

1. Vuelve al codespace y confirma que la conversación de filtrado está en el modo Interactive.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Crea un agente personalizado llamado QA en .github/agents/qa.agent.md. Debe comprobar las funciones frente a sus incidencias y requisitos acordados, seguir las instrucciones del repositorio, ejecutar la habilidad quality-checks, utilizar Playwright MCP para verificar el comportamiento y añadir pruebas cuando falte cobertura.

   Haz que informe de cada requisito como superado, fallido o bloqueado, con las pruebas correspondientes. Debe preguntar antes de modificar código de implementación y no debe confirmar cambios ni abrir solicitudes de incorporación de cambios.

   Por ahora solo crea el perfil para que pueda revisarlo.
   ```

## Inspeccionar el perfil

Antes de utilizar el nuevo agente, revisa su perfil para confirmar que Copilot ha recogido el flujo de trabajo y los límites previstos de control de calidad. Así evitarás que un agente incompleto o demasiado amplio modifique la función cuando solo quieres verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, pero incluirlo proporciona al agente un nombre visible claro.
3. Lee las instrucciones del perfil y confirma que el control de calidad comienza con los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y utiliza Playwright MCP.
4. Confirma que el control de calidad informa de las pruebas correspondientes, pregunta antes de modificar código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si el perfil generado omite alguna de estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecutar el control de calidad frente a la incidencia

Copilot CLI carga los agentes del proyecto cuando comienza una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y, después, selecciona el control de calidad para que pueda utilizar la incidencia y las decisiones de planificación que ya están en contexto.

1. Habilita el agente con el siguiente prompt:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que no aparezca en la lista de agentes disponibles. Sí está disponible y el comando anterior lo activará.

2. Utiliza el siguiente prompt para pedir al agente de control de calidad que revise la función:

   ```plaintext
   Revisa la función de filtrado frente a la incidencia y las decisiones de nuestro plan. ¿Está lista para una solicitud de incorporación de cambios?
   ```

3. ¡El agente de control de calidad se pone a trabajar!
4. Lee el informe que proporciona cuando termina.

## Resumen y siguientes pasos

Has añadido un rol especializado reutilizable al flujo de trabajo y revisado su trabajo. En esta lección:

- has explorado cómo trabaja un agente personalizado con instrucciones, habilidades y herramientas MCP;
- has creado e inspeccionado un perfil reutilizable de control de calidad;
- has seleccionado el agente de control de calidad y revisado sus resultados frente a la incidencia de filtrado.

Ahora tienes preparados para revisión la implementación, la actualización de las habilidades, el perfil de control de calidad, las pruebas y el informe de verificación. A continuación, [los reunirás en una solicitud de incorporación de cambios de la función y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
