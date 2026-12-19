# Agentes SDD de insigniadigital

Los perfiles de Claude Code están en `.claude/agents/` y los de Codex en `.codex/agents/`. Las habilidades de cada proyecto explican los procedimientos. El coordinador elige automáticamente los perfiles y las habilidades aplicables según docs/SDD.md. Los nombres son opcionales.

| Agente | Responsabilidad |
|---|---|
| spec-tester | Derivar las pruebas del contrato antes de implementar. |
| implementer | Implementar una fase sin especialista asignado o con alcance distinto. |
| quality-auditor | Emitir el dictamen final sobre la spec, los cambios y la evidencia. |
| arquitecto | Revisa límites entre módulos, dependencias y contratos antes de implementar. |
| auditor-solid | Revisa mantenibilidad y principios SOLID en el cambio implementado. |
| qa-tester | Ejecuta las verificaciones de cierre de fase y contrasta el resultado con los criterios de aceptación. |
| backend-specialist | Implementa cambios en la API y la lógica de servidor de la fase autorizada. |
| frontend-specialist | Implementa cambios de interfaz, estado e integración con los contratos públicos. |

## Coordinación de una fase

Primero acuerda el contrato. Asigna archivos distintos a cada especialista. Evita encargar la misma edición a implementer y a un especialista. Para trabajo simultáneo usa ramas o worktrees separados cuando corresponda. Después de integrar, qa-tester verifica los resultados y quality-auditor revisa la evidencia. El coordinador registra el resultado en docs/reports y actualiza Estado en la spec.

Los revisores arquitecto y auditor-solid tienen configuración de solo lectura. QA necesita ejecutar comandos que pueden generar artefactos de pruebas. Su independencia depende de mantener la separación de tareas. Si la sesión carece de delegación, documenta la revisión propia como tal.
