---
title: "Lección 10 - Resumen y próximos pasos"
description: "Repasa el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI durante un flujo de trabajo continuo en Tailspin Toys:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado preparada;
- añadiste valoraciones con estrellas, revisaste el resultado en un navegador reenviado y fusionaste manualmente tu primera solicitud de incorporación de cambios (PR);
- partiste de la incidencia de filtrado, definiste el enfoque en el modo Plan, construiste la funcionalidad en Autopilot y la revisaste en Interactive;
- orientaste al agente con instrucciones personalizadas y después adaptaste la habilidad existente `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadiste el servidor MCP de Playwright y lo usaste para explorar el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de control de calidad para evaluar requisitos, cobertura, resultados de habilidades y evidencia del navegador;
- revisaste el cambio completo del filtrado y autorizaste Agent Merge para su PR;
- exploraste comandos de barra para gestionar el contexto, los modelos, las sesiones compartidas y la delegación opcional a la nube.

## Lo que has creado

El taller tiene dos hitos de PR, cada uno en una rama propia basada en la rama `main` actualizada:

1. **Valoraciones con estrellas:** muestra la valoración existente de `starRating` y un estado explícito sin valorar en las tarjetas de juego.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la funcionalidad, personaliza el informe de `quality-checks`, crea un perfil de control de calidad e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, has usado la misma conversación y rama. Hemos combinado ese trabajo en una sola PR para agilizar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: mediante pruebas automatizadas, inspección manual del navegador y exploración del navegador con MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos e informó de los resultados con tu nuevo formato. El agente de control de calidad reunió esos resultados con la revisión de los requisitos y la cobertura de pruebas antes de la PR.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de control de calidad que no necesite nuevas pruebas puede ser correcta. Revisa el código y la evidencia antes de autorizar la combinación y actualiza la evidencia afectada después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de control de calidad y configurado un servidor MCP. Reutiliza estas personalizaciones en distintas conversaciones y ajústalas a las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen roles especializados y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Haz coincidir el **modo y el modelo** con la tarea. Usa **Plan** para reflexionar sobre un enfoque antes de construir, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para modificaciones rutinarias y uno con mayor capacidad para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente *qué* quieres crear, *por qué* y *cómo* cambia de forma significativa el resultado.

## Más por explorar

Has cubierto el flujo principal. Estas funciones adicionales de la CLI merecen una visita:

- `/review` para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck` para debatir un problema y obtener otra perspectiva;
- `/fleet` para coordinar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea independiente;
- `/delegate` para enviar una tarea al agente de la nube de Copilot.

## Próximos pasos

¡La mejor manera de mejorar con cualquier herramienta es seguir utilizándola! Úsala con código de producción, proyectos personales o esa pequeña aplicación que llevas años pensando crear. Comparte lo aprendido con tu equipo y aprende de sus experiencias. Y, como siempre, consulta la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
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
