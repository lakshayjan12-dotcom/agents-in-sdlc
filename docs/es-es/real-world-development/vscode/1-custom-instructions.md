---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las instrucciones personalizadas permiten proporcionar a Copilot el contexto y los estándares necesarios para trabajar con el repositorio.

## Archivos de instrucciones

Usa `.github/copilot-instructions.md` para información general y `.github/instructions/*.instructions.md` para reglas específicas por lenguaje, ruta o tarea.

## Explora las instrucciones del proyecto

Abre las instrucciones existentes y observa cómo describen el proyecto, el formato, las pruebas y la capa de datos. Identifica qué instrucciones se aplican a los archivos que vas a modificar.

## Crea una rama

Crea una rama independiente para experimentar con las instrucciones sin afectar a `main`.

```bash
git checkout -b custom-instructions-vscode
```

## Usa Copilot antes de actualizar las instrucciones

Pide a Copilot que realice un cambio pequeño y documente el resultado. Observa qué comportamiento depende de las instrucciones actuales.

## Añade un nuevo estándar

Añade una regla clara, por ejemplo exigir comentarios TSDoc en el nuevo código TypeScript. Confirma que el campo `applyTo` cubre los archivos adecuados.

## Vuelve a ejecutar la solicitud

Reinicia o inicia una nueva conversación para que Copilot cargue las instrucciones actualizadas. Compara el nuevo diff con el anterior.

## Confirma y crea una solicitud de incorporación de cambios

Revisa el diff y las pruebas. Confirma los cambios, publica la rama y crea una solicitud de incorporación de cambios. Fusiona solo después de revisar los resultados.
