# Definition of Done del equipo

Resumen de la DoD acordada en GPR-16, con los dos criterios que añadió la retrospectiva del Sprint 2 (acción de mejora GPR-140).

Una tarea está **hecha** cuando cumple todo esto:

1. Cumple los criterios de aceptación de su historia en Jira.
2. El código tiene tests y `python -m pytest` pasa.
3. Ha entrado en `main` mediante un PR revisado por otro miembro. **El revisor se asigna al abrir el PR y revisa en menos de 48 h** (nuevo, GPR-140).
4. La documentación (README o `docs/`) explica cómo ejecutarlo.
5. No expone datos personales: las personas físicas aparecen seudonimizadas y las salidas no se suben al repositorio.
6. **La tarea de Jira tiene sus horas registradas al cerrarla** (GPR-140). En este proyecto, la duración de cada tarea en Jira se toma como sus horas reales (GPR-119).

Una historia está hecha cuando lo están todas sus subtareas y el Product Owner la ha visto en una review. Una tarea que el equipo decide no hacer se cierra con la etiqueta `descartada` y un comentario con el motivo.

La plantilla de PR (`.github/pull_request_template.md`) recoge estas comprobaciones.
