---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar, prepara tu cuenta de GitHub, Visual Studio Code y el repositorio de Tailspin Toys.

## Prepara el repositorio

Para crear una copia del repositorio, usa la [plantilla de Tailspin Toys][tailspin-template]. Selecciona **Use this template** y después **Create a new repository**.

![Botón Use this template](../../../_images/ex0-use-template.png)

Si completas el taller como parte de un evento dirigido por GitHub o Microsoft, sigue las instrucciones de las personas responsables. En otro caso, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

Anota la ruta que hayas creado (**nombre-de-organizacion-o-usuario/nombre-del-repositorio**) porque la necesitarás después.

> [!NOTE]
> **Tu lista de trabajo pendiente está preparada**
>
> Cuando crees el repositorio a partir de la plantilla, se genera automáticamente una lista de incidencias de GitHub. Trabajarás con ellas durante el taller; no necesitas crear ninguna.

## Crea un Codespace

Navega al nuevo repositorio, selecciona el botón verde **Code**, abre la pestaña **Codespaces** y selecciona **+** para crear un Codespace.

![Selecciona el botón Code](../../../_images/ex0-code-button.png)

![Crea un Codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Volverás al Codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

## Configura Copilot Chat

Si utilizas un Codespace, la extensión GitHub Copilot Chat debería estar disponible. Si usas una instalación local de VS Code, instala la extensión desde el Marketplace y autentícate con tu cuenta de GitHub.

1. Vuelve al Codespace.
2. Selecciona el icono **Copilot Chat** en el editor.
3. Escribe «Hello world» en la ventana de chat y pulsa <kbd>Enter</kbd>.
4. Si se solicita, inicia sesión en tu cuenta de GitHub.

![Aviso de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumen

Has creado una copia del repositorio y preparado el entorno en el que utilizarás GitHub Copilot Chat y el modo agente.

## Siguiente paso

Continúa con el [Ejercicio 1 - Instrucciones personalizadas][next-lesson].

## Recursos

- [Información general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[next-lesson]: ../1-custom-instructions/
