---
title: "Lección 12 - Desplegar el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y comprobar el cuestionario espacial publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale al cuestionario espacial una ubicación pública desplegándolo con GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar el despliegue, pero tú sigues siendo responsable de revisar los cambios y confirmar que el sitio esté publicado.

En esta lección:

- pedirás a Copilot que configure un despliegue con GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarlos;
- seguirás el despliegue y verificarás el sitio publicado.

## Escenario

El cuestionario espacial ya está en un repositorio de GitHub, pero las personas todavía necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hace disponible mediante una URL pública sin añadir un servidor ni una dependencia de ejecución.

## Pedir a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y enviar código. Revisa tu configuración de aprobaciones y el repositorio de destino antes de enviar este prompt. Con **Approve all**, no esperes una confirmación independiente.

En la sesión de la aplicación Copilot para `space-quiz`, envía este prompt:

```plaintext
Prepara un despliegue con GitHub Pages para este repositorio. Crea un flujo de trabajo de GitHub Actions que compile el sitio web si fuera necesario y lo despliegue en GitHub Pages después de que los cambios lleguen a la rama predeterminada. Añade un README que describa la aplicación y cómo ejecutarla localmente si todavía no existe. Crea una solicitud de incorporación de cambios con estos cambios y comunica su enlace, así como cualquier configuración o permiso de Pages necesario. No combines los cambios, no habilites la combinación automática, no cambies la configuración de Pages ni realices el despliegue. Detente y espera mi revisión.
```

## Revisar el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README solo se añade si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación y despliegue del flujo de trabajo, los desencadenadores y los permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada, no desde una solicitud de incorporación de cambios sin combinar.
4. Solicita las correcciones necesarias y revisa la comparación actualizada. Espera a que las comprobaciones necesarias de la solicitud de incorporación de cambios pasen antes de autorizar la combinación.

## Autorizar la combinación y el despliegue

> [!WARNING]
> El siguiente prompt autoriza al agente a combinar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíalo solo después de completar la revisión y confirmar el repositorio y la solicitud de incorporación de cambios. La configuración de aprobaciones puede permitir estas acciones sin una solicitud de confirmación independiente.

Reemplaza `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que has revisado y, después, envía este prompt independiente:

```plaintext
He revisado la solicitud de incorporación de cambios <PR_NUMBER> de este repositorio y autorizo su combinación y despliegue. Habilita GitHub Pages mediante GitHub Actions, combina esa solicitud de incorporación de cambios solo después de que las comprobaciones necesarias se hayan completado correctamente y supervisa el despliegue hasta que termine. Comunícame la URL final del sitio publicado. Si no tienes permiso para habilitar Pages o combinar la solicitud, indícame exactamente qué tengo que aprobar o hacer; no informes de que se ha completado hasta que el sitio esté publicado.
```

![Diagrama de tres fases: una solicitud de incorporación de cambios de space-quiz combinada; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el cuestionario espacial publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verificar el despliegue

1. Sigue la ejecución del despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que el cuestionario espacial se carga.

Si el agente no puede habilitar Pages ni combinar la solicitud de incorporación de cambios, sigue las instrucciones específicas que te proporcione. No des por terminada la tarea hasta que el despliegue termine correctamente y el sitio publicado se cargue.

## Resumen y siguientes pasos

Tu cuestionario espacial ya está disponible como sitio publicado y has verificado el despliegue en lugar de confiar únicamente en el informe del agente. Continúa con la [Lección 13: Revisión y siguientes pasos][next-lesson].

[next-lesson]: ../13-review/
