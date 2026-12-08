---
title: "Lección 10 - Conclusión y siguientes pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo de trabajo continuo de Tailspin Toys. Has:

- preparado un codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado preconfigurada;
- añadido valoraciones por estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera solicitud de incorporación de cambios (PR);
- empezado desde la incidencia de filtrado, definido el enfoque en el modo Plan, construido la función en el modo Autopilot y revisado el resultado en el modo Interactive;
- orientado al agente con instrucciones personalizadas, personalizado la habilidad existente `quality-checks` y utilizado esta para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadido el servidor Model Context Protocol (MCP) de Playwright y utilizado para explorar el filtrado en un navegador real;
- creado y seleccionado un agente personalizado de control de calidad (QA) para evaluar requisitos, cobertura, resultados de la habilidad y evidencias del navegador;
- revisado el cambio completo de filtrado y autorizado Agent Merge para la solicitud de incorporación de cambios del filtrado;
- explorado comandos de barra para contexto, modelos, compartir sesiones y delegación opcional a la nube.

## Qué has entregado

El taller tiene dos hitos de solicitudes de incorporación de cambios, cada uno en su propia rama creada a partir de `main` actualizado:

1. **Valoraciones por estrellas:** muestra el `starRating` existente y un estado explícito de sin valorar en las tarjetas de los juegos.
2. **Flujo de trabajo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y las aplica a la función, personaliza el informe de `quality-checks`, crea un perfil de control de calidad e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su solicitud de incorporación de cambios, has utilizado la misma conversación y rama. Hemos combinado ese trabajo en una única solicitud de incorporación de cambios para agilizar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: pruebas automatizadas, tu propia inspección en el navegador y la exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y informó de ellas con el nuevo formato. El control de calidad reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de crear la solicitud de incorporación de cambios.

Las pruebas añadidas deben cerrar lagunas reales; una ejecución de control de calidad que no necesite nuevas pruebas puede ser correcta. Revisa el código y las evidencias antes de autorizar la combinación y actualiza las evidencias afectadas después de realizar cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas a Copilot dan forma a su trabajo. En este taller, has actualizado instrucciones, personalizado una habilidad, creado un perfil de control de calidad y configurado un servidor MCP. Reutiliza estas personalizaciones en distintas conversaciones y ajústalas a medida que cambien las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen roles especializados y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Haz coincidir el **modo y el modelo** con la tarea. Utiliza **Plan** para reflexionar sobre un enfoque antes de construir, **Interactive** para participar activamente en cambios concretos y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para modificaciones rutinarias y uno con más capacidad para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente *qué* quieres construir, *por qué* y *cómo* modifica de forma significativa el resultado.

## Más por explorar

Has completado el flujo de trabajo principal. Algunas funciones más de la CLI que merece la pena conocer:

- `/review`, para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck`, para hablar sobre un problema y obtener otra perspectiva;
- `/fleet`, para orquestar subtareas independientes en paralelo;
- `/worktree`, para aislar una tarea independiente;
- `/delegate`, para enviar una tarea al agente en la nube de Copilot.

## Siguiente pasos

¡La mejor manera de mejorar con cualquier herramienta es seguir utilizándola! Úsala para código de producción, proyectos personales o aquella pequeña aplicación que tienes en mente desde hace años y nunca has llegado a crear. Comparte lo aprendido con tu equipo y aprende de lo que ellos hayan descubierto. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Información sobre GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
