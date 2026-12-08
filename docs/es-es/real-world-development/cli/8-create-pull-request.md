---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas juntos y, después, crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Tu implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Tú combinaste tú mismo la solicitud de valoración por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la función, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de control de calidad en varias solicitudes de incorporación de cambios. Para agilizar el taller, hemos mantenido el flujo completo de filtrado y calidad en una única conversación y rama, y todo ese trabajo se incluirá en esta solicitud de incorporación de cambios.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de las fusiones;
- inspeccionarás el cambio completo de la función y las pruebas de verificación;
- crearás la solicitud de incorporación de cambios de filtrado;
- habilitarás Agent Merge solo después de la revisión y confirmarás que la solicitud de incorporación de cambios se ha combinado.

## Escenario

A lo largo del flujo de trabajo de filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el resto del trabajo de solicitudes de incorporación de cambios, pero mantener bajo el control de la persona desarrolladora la autorización de combinación.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot trabaja sobre los elementos que bloquean la solicitud de incorporación de cambios: corrige las comprobaciones de integración continua (CI) que fallen, responde a comentarios de revisión y realiza un rebase cuando sea necesario. Después habilita la combinación automática de GitHub cuando la configuración del repositorio lo permita.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está preparado antes de habilitar Agent Merge.

## Utilizar Agent Merge para gestionar la solicitud de incorporación de cambios

Ahora que todo el código está creado, vamos a revisarlo conjuntamente, crear la solicitud de incorporación de cambios y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve al codespace.
2. Abre el cuadro de diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud de incorporación de cambios nueva mediante el comando `/pr create`.
5. Activa la combinación mediante agente con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la solicitud de incorporación de cambios. Cuando todo se haya completado correctamente, realizará la combinación.
7. Asegúrate de ver un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite aprobaciones obligatorias, protección de ramas, colas de combinación, configuración del repositorio ni permisos ausentes. Si se bloquea, lee el motivo indicado y completa manualmente la combinación revisada cuando lo permita el repositorio.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación del código, y ahora el proceso de solicitudes de incorporación de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de las fusiones;
- inspeccionado el cambio completo de la función y las pruebas de verificación;
- creado la solicitud de incorporación de cambios de filtrado;
- habilitado Agent Merge solo después de la revisión y confirmado que la solicitud de incorporación de cambios se ha combinado.

A continuación, [explorarás más comandos de barra útiles de Copilot CLI][next-lesson] para contexto, modelos, compartir sesiones y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
