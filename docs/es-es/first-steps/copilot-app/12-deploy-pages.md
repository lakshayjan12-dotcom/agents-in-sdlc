---
title: "Lección 12 - Despliega el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y verificar el cuestionario Space Quiz en vivo."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale al cuestionario Space Quiz un espacio público mediante GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar el despliegue, pero tú seguirás siendo responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección vas a:

- pedir a Copilot que configure un despliegue con GitHub Pages;
- revisar el flujo de trabajo y la solicitud de incorporación de cambios antes de fusionarla;
- seguir el despliegue y verificar el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hará accesible desde una URL pública sin añadir un servidor ni una dependencia de runtime.

## Pide a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar este aviso. Con **Approve all**, no esperes otro aviso de confirmación.

En la sesión de la aplicación Copilot de `space-quiz`, envía este aviso:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación y despliegue del flujo de trabajo, los activadores y los permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada, no desde una solicitud de incorporación de cambios sin fusionar.
4. Solicita las correcciones necesarias y revisa el nuevo diff. Espera a que superen las comprobaciones necesarias de la solicitud de incorporación de cambios antes de autorizar la fusión.

## Autoriza la fusión y el despliegue

> [!WARNING]
> La siguiente solicitud autoriza al agente a fusionar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la PR. Las opciones de aprobación pueden permitir estas acciones sin otro aviso de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que hayas revisado y envía esta solicitud separada:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres fases: una solicitud de incorporación de cambios fusionada de space-quiz; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el sitio activo de Space Quiz en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifica el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que Space Quiz se carga.

Si el agente no puede activar Pages o fusionar la solicitud de incorporación de cambios, sigue las instrucciones específicas que proporcione. No consideres completa la tarea hasta que el despliegue haya terminado y el sitio activo se pueda cargar.

## Resumen y próximos pasos

Tu aplicación Space Quiz ya está disponible como sitio activo y has verificado el despliegue en lugar de confiar únicamente en el informe del agente. Continúa con la [Lección 13: Revisión y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
