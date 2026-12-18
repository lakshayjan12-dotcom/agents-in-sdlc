---
title: "Lección 7 - Crea y utiliza un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combina los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has usado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección:

- explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- crearás y revisarás un perfil reutilizable de control de calidad;
- seleccionarás el agente de control de calidad y revisarás sus conclusiones frente a la incidencia del filtrado.

## Escenario

Tailspin Toys quiere una revisión uniforme de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento del navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar ese proceso y proporcionar un informe reutilizable.

## Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe su finalidad, instrucciones y herramientas disponibles. En este taller, definirás el rol de control de calidad en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen funciones distintas: las instrucciones del repositorio describen los estándares del equipo, la habilidad `quality-checks` reúne comprobaciones repetibles, Playwright MCP proporciona herramientas de navegador y el perfil de control de calidad indica a Copilot cómo usar esas capacidades para evaluar requisitos e informar de los resultados. No reemplaza las personalizaciones ni requiere otra conversación.

## Crea el perfil de control de calidad

Antes de abrir la PR de la funcionalidad, pedirás a Copilot que cree un perfil reutilizable de control de calidad. El perfil definirá las comprobaciones que realiza y los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en el modo Interactive.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de usar el nuevo agente, revisa el perfil para confirmar que Copilot ha capturado el flujo y los límites previstos.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, pero incluirlo proporciona un nombre claro de visualización.
3. Lee las instrucciones del perfil y confirma que el agente de control de calidad empieza por los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y usa Playwright MCP.
4. Confirma que informa de evidencia, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si el perfil generado omite alguna responsabilidad o límite, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta el control de calidad frente a la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y selecciona el agente de control de calidad para que pueda usar la incidencia y las decisiones de planificación ya presentes en el contexto.

1. Activa el agente con la siguiente solicitud:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que no aparezca inmediatamente en la lista de agentes disponibles. Está creado y el comando anterior lo activará.

2. Usa la siguiente solicitud para pedir al agente de control de calidad que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. ¡El agente de control de calidad empieza a trabajar!
4. Lee el informe que proporciona al terminar.

## Resumen y próximos pasos

Has añadido un rol especializado reutilizable al flujo de trabajo y revisado su trabajo. En esta lección:

- has explorado cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- has creado y revisado un perfil reutilizable de control de calidad;
- has seleccionado el agente de control de calidad y has revisado sus conclusiones frente a la incidencia del filtrado.

Ya tienes lista la implementación, la actualización de la habilidad, el perfil de control de calidad, las pruebas y el informe de verificación para revisarlos. Después, [los reunirás en una PR de funcionalidad y usarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
