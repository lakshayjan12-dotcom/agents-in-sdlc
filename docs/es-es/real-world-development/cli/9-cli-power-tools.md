---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente tareas a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con ella. Estos comandos muestran funcionalidades avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`.

En esta lección:

- usarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto;
- usarás `/model` para explorar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás comandos opcionales para trabajo en paralelo, worktrees y delegación al agente de la nube.

## Explora el contexto de Copilot CLI

Cuando trabajes en tareas mayores o complejas, es posible que alcances el límite de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando hace falta y tú puedes inspeccionarla o compactarla con comandos de barra.

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce `/context`.
3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación con `/compact`.
5. Introduce `/context` de nuevo y compara el resultado.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando la ventana se llena. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta y quieras una conversación nueva.

## Elige el modelo

Los distintos modelos tienen fortalezas diferentes y los desarrolladores tienen preferencias distintas. Copilot CLI permite enumerar y seleccionar el modelo que quieres usar.

1. Introduce `/model`.
2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` de tu versión instalada.
2. Si quieres compartir esta sesión, elige el destino que mejor se adapte a tus necesidades, como `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones pueden incluir solicitudes, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no haya previsto compartir.

## Opcional: escala el trabajo o delega

El taller principal está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea al agente de la nube de Copilot, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Antes de probarlos, empieza una tarea nueva con un alcance claro y revisa el resultado mediante tu flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente de la nube][cloud-workshop].

## Resumen y próximos pasos

Usar comandos de barra permite configurar Copilot CLI, compartir sesiones y ver qué ocurre entre bastidores.

En esta lección:

- has usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto;
- has usado `/model` para explorar los modelos disponibles;
- has aprendido cómo `/share` puede exportar o compartir una sesión;
- has explorado comandos opcionales para trabajo en paralelo, worktrees y delegación al agente de la nube.

Hay más comandos de barra disponibles y más cosas que explorar con Copilot CLI. Cerramos el recorrido [revisando lo aprendido][next-lesson] y los próximos pasos para seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente de la nube de Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
