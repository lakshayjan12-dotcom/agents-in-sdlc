---
title: "Lección 6 - Valida la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya hemos destacado que escribir código es más que escribir código. Hay que trabajar con datos y servicios externos y permitir que Copilot disponga de automatizaciones adicionales. Aquí es donde entran los servidores MCP. Los servidores MCP permiten a Copilot ir más allá de las funciones integradas en la CLI y proporcionar más herramientas y servicios.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo usa Copilot CLI;
- añadirás el servidor MCP de Playwright si aún no está disponible;
- pedirás al agente que controle un navegador y explore la funcionalidad de filtrado.

## Escenario

Las pruebas unitarias y de extremo a extremo son importantes, pero validar las actualizaciones de la interfaz requiere interactuar con ella. Debes permitir que Copilot use el sitio web como lo haría un usuario para automatizar aún más los cambios y tener más confianza en que las actualizaciones funcionan como se espera.

## Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Gracias a MCP, los agentes pueden comunicarse con ellos en tiempo real y acceder a información actualizada o realizar acciones por ti.

Las herramientas y los recursos se acceden mediante un servidor MCP, que actúa como puente entre el agente y las herramientas externas.

Algunos servidores MCP conocidos son:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona capacidades de automatización de navegador con Playwright.

Hay muchos servidores MCP disponibles. GitHub hospeda un [registro MCP][mcp-registry] para facilitar su detección y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usarlos, revisa el código fuente, verifica el editor y considera las implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si el servidor MCP de Playwright todavía no está disponible, añádelo para que Copilot pueda interactuar con el sitio web como lo haría un usuario.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos de configuración y continúa con la siguiente sección.

1. Vuelve a tu Codespace.
2. Abre el diálogo para añadir un servidor MCP con el siguiente comando en Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. En **name**, introduce `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** pulsando <kbd>Enter</kbd> y después <kbd>Tab</kbd>.
5. Pega el siguiente texto en el diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el nuevo servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del diálogo MCP.

## Pide a Copilot que explore la funcionalidad mediante Playwright

Antes comprobaste manualmente que la funcionalidad funcionaba. Ahora usa el servidor MCP de Playwright disponible en Copilot para hacer lo mismo.

1. Usa la siguiente solicitud para indicar a Copilot que use Playwright MCP y valide la funcionalidad:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> No necesitas indicarle explícitamente a Copilot que use el servidor MCP, porque normalmente lo descubrirá por sí mismo. Aun así, ayudarle a saber qué herramienta debe usar puede mejorar la consistencia y ahorrar algunos tokens.

2. Observa cómo Copilot describe los distintos pasos que realiza en el navegador para confirmar el funcionamiento.
3. Lee el informe y verifica que todo se comporta como se espera.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio, detendrá el servidor y te entregará un informe.

## Resumen y próximos pasos

¡Enhorabuena! Has usado el servidor MCP de Playwright para explorar tu funcionalidad en un navegador real desde Copilot CLI.

En esta lección:

- has aprendido qué es Model Context Protocol (MCP) y cómo lo usa Copilot CLI;
- has añadido el servidor MCP de Playwright si no estaba disponible;
- has pedido al agente que controle un navegador y explore la funcionalidad de filtrado.

Después, [crearás un agente personalizado de control de calidad][next-lesson] que reúne la habilidad y las herramientas de navegador en un rol especializado.

## Recursos

- [Qué es MCP y por qué está en boca de todos][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
