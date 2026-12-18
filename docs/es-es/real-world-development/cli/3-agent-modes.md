---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Comenzamos añadiendo una función pequeña al proyecto, pero los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse en el flujo de trabajo existente de una organización y garantizar que creemos las cosas adecuadas del modo adecuado. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo con agentes: empezarás desde una incidencia, validarás el código y la funcionalidad y, finalmente, fusionarás los cambios.

> [!NOTE]
> Usarás la misma conversación y la misma rama mientras continúas el flujo de la funcionalidad. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para distintos tipos de archivos, pero usaremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la nueva funcionalidad con el modo Autopilot;
- revisarás el código;
- validarás la funcionalidad manualmente en un navegador reenviado.

A medida que avances, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación con MCP, crearás un agente de control de calidad y abrirás la solicitud de incorporación de cambios de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan filtrar los juegos por categoría y editor. La incidencia del trabajo pendiente describe la funcionalidad, pero hay que acordar detalles como la combinación de categorías antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

La incorporación de agentes de IA al flujo de desarrollo no cambia los fundamentos; si acaso, los hace aún más importantes. La mayoría de los desarrolladores sigue un flujo similar:

1. Empieza con una incidencia registrada que describe el trabajo.
2. Crea un plan de lo que hay que construir.
3. Construye y revisa el código.
4. Ejecuta las pruebas para validar el código.
5. Valida manualmente la nueva funcionalidad.
6. Crea una solicitud de incorporación de cambios (PR).
7. Cuando se haya revisado el código y el proceso de integración continua haya terminado correctamente, fusiona el código.

> [!NOTE]
> Los detalles exactos varían según el equipo y la organización, pero la mayoría siguen una variante del flujo anterior.

Al seguir este enfoque, garantizas que el código generado por IA cumple los requisitos y pasa el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y usa Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de comenzar el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones con estrellas está fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de dirección para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la solicitud y volver a la pestaña **Session**.

Observa que la solicitud comienza con `#7` (o un número similar). El carácter `#` permite incorporar una incidencia o solicitud de incorporación de cambios de GitHub al contexto.

## Planifica la funcionalidad de filtrado

La planificación permite acordar el enfoque antes de entregárselo a Copilot. Es recomendable dedicar tiempo a planificar cualquier trabajo complejo.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador situado debajo del campo muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente solicitud:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empezará a explorar el proyecto y a determinar el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre el funcionamiento del filtrado. Responde según tus preferencias; no hay respuestas incorrectas.
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Aprueba Autopilot

Con el plan escrito y revisado, es el momento de implementarlo. Deja que Copilot haga el trabajo con Autopilot.

1. Selecciona **Accept plan and build on autopilot (recommended)**, o la opción con una etiqueta similar de tu versión instalada.
2. Confirma que el indicador situado debajo del campo muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, por lo que debes revisar primero el plan. Si Copilot indica que faltan dependencias o hay un conflicto de puertos, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Cuando se haya generado el código, debes revisarlo antes de fusionarlo, igual que cualquier otro código.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

El código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como antes y abrir el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor que inició.

## Resumen y próximos pasos

Has usado diferentes modos de conversación para crear y revisar una funcionalidad. En esta lección:

- has iniciado una nueva conversación de Copilot desde una incidencia de GitHub;
- has definido los requisitos en el modo Plan;
- has implementado la nueva funcionalidad con el modo Autopilot;
- has revisado el código;
- has validado manualmente la funcionalidad en un navegador reenviado.

Después, profundizaremos en la generación de código y la documentación al [usar instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-command-reference]

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-command-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
