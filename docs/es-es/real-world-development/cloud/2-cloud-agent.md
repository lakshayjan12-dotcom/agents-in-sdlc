---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Asignarás una incidencia de GitHub a Copilot cloud agent y supervisarás el trabajo que realiza en segundo plano.

## Introducción a cloud agent

Cloud agent crea una sesión remota, analiza el repositorio y puede preparar una solicitud de incorporación de cambios. Describe qué debe cambiar, qué comportamiento debe conservarse y cómo debe verificarse el resultado.

## Configura el entorno

Comprueba que el repositorio puede arrancar y ejecutar las comprobaciones. Si cloud agent necesita preparar el entorno, usa `.github/copilot-setup-steps.yml` y define únicamente las acciones necesarias.

```yaml
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
```

## Asigna una incidencia

Selecciona una incidencia bien delimitada y proporciona el contexto necesario. Evita solicitar varios cambios no relacionados a la vez.

## Revisa el trabajo generado

Supervisa la sesión y abre la solicitud de incorporación de cambios asociada. Revisa el diff, las pruebas y los resultados de las comprobaciones antes de autorizar la combinación.

## Resumen y próximos pasos

Has delegado una tarea asincrónica y establecido una revisión basada en evidencia. Continúa con los agentes personalizados.
