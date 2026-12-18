---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las instrucciones personalizadas proporcionan a GitHub Copilot cloud agent el contexto y los estándares necesarios para trabajar con el repositorio.

## Archivos de instrucciones

Usa `.github/copilot-instructions.md` para información general del repositorio y `.github/instructions/*.instructions.md` para reglas específicas por lenguaje, ruta o tarea.

> [!NOTE]
> Los formatos admitidos y las opciones de configuración varían según el entorno. Consulta la documentación de instrucciones personalizadas antes de basarte en un formato concreto.

## Explora las instrucciones del proyecto

Abre `.github/copilot-instructions.md` y revisa su descripción del proyecto y sus normas de programación. Después explora `.github/instructions/` para ver las instrucciones de Astro, Drizzle y pruebas.

## Añade un nuevo estándar

Añade una regla para exigir comentarios TSDoc en el nuevo código TypeScript. Mantén las instrucciones breves, específicas y actualizadas.

## Confirma y revisa la actualización

Revisa el diff, confirma los cambios en una rama y crea una solicitud de incorporación de cambios. Comprueba que la norma es clara y que no altera el comportamiento de la aplicación.

## Resumen y próximos pasos

Has definido la orientación que Cloud Agent aplicará a sus cambios. Continúa con la siguiente lección para asignar una tarea completa.
