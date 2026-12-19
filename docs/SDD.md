# Desarrollo guiado por especificaciones en insigniadigital

Ejecuta `mvn test` en contact-api. Valida el sitio local con correo simulado.

## Cómo continuar en cualquiera de las dos herramientas

Trabaja en la raíz que contiene esta guía. Usa el mismo nombre en kebab-case para spec, plan e informe. Al cambiar de asistente, lee Estado, el plan y el último informe, y revisa los cambios locales antes de retomar. Conserva el trabajo anterior.

| Etapa | Codex | Claude Code | Resultado |
|---|---|---|---|
| Especificar | `$generar-spec` | `/generar-spec` | docs/specs/nombre.md |
| Planificar | `$plan-sdd` | `/plan-sdd` | docs/plans/nombre.md |
| Probar primero | `$tests-no-regresion` | `/tests-no-regresion` | Una prueba por criterio |
| Comprobar el flujo | `$smoke` | `/smoke` | Resultado observado |
| Verificar y cerrar | `$verificar-sdd` | `/verificar-sdd` | docs/reports/nombre.md y Estado |

## Coordinación automática por requerimiento

1. Identifica el resultado solicitado, repositorios y límites. Selecciona los perfiles disponibles en la sesión y las habilidades locales por su descripción. Lee sus SKILL.md y proporciona a cada especialista las rutas y criterios necesarios. Si un perfil no está cargado, usa un subagente nativo disponible con el mismo encargo y sus instrucciones locales. No actives GPTs personales por coincidencia temática.
2. En la primera ronda lanza simultáneamente los análisis independientes. Por ejemplo, arquitecto revisa contratos mientras el especialista de cada módulo inspecciona su impacto. Si ya existe un contrato estable, spec-tester puede diseñar pruebas en paralelo sin ver la implementación. Para una consulta, revisión o plan, mantén ese alcance. En tareas indivisibles evita duplicar el trabajo.
3. El coordinador consolida la spec y el plan con generar-spec y plan-sdd cuando haya cambios funcionales. Reutiliza los existentes. Una petición de implementación permite avanzar dentro del alcance definido. Aclara las decisiones materiales pendientes. Si solo se pidió especificar o planear, termina en ese entregable.
4. Define para cada subagente objetivo, contrato, archivos exclusivos, habilidad, verificación y resultado esperado. Usa spec-tester con tests-no-regresion para registrar el fallo antes de corregirlo cuando sea viable. Tras fijar el contrato, lanza frontend-specialist y backend-specialist simultáneamente si intervienen ambos. Usa mcp-specialist solo para MCP. Usa implementer en tareas sin especialista. No asignes un mismo cambio a dos agentes.
5. Mantén un único editor por archivo. Coordina también migraciones, archivos generados, procesos de build, puertos y datos de prueba. Aísla tareas incompatibles o espera su dependencia. Reserva la spec, el plan, el informe y la integración al coordinador. Continúa el trabajo independiente mientras avanzan los demás. Espera y revisa sus resultados antes de cerrar.
6. Sobre el cambio integrado, ejecuta qa-tester y la revisión de auditor-solid en paralelo cuando procedan. Usa smoke si hay un flujo observable y un destino seguro. Tras las pruebas, quality-auditor contrasta la evidencia y verificar-sdd registra el cierre. Si hay fallos, corrige y repite las comprobaciones afectadas. Declara las pruebas pendientes.
7. En el resumen identifica habilidades usadas, tareas realmente ejecutadas en paralelo, validaciones y bloqueos. Si una herramienta carece de delegación, aplica las habilidades en la sesión principal e indica que no hubo revisión independiente.

### Elección de habilidades disponibles

- Para una historia transversal del ERP usa deliver-erp-user-story desde Eclipse. Para una regresión usa fix-erp-bug. Para Angular ERP combina build-erp-module con test-erp-module. Para Spring ERP combina build-erp-microservice con test-erp-microservice.
- Para cambios de esquema usa design-erp-database y database-migration-handoff. Para altas de pantallas revisa register-screen-database y document-erp-screen. Para certificación selecciona prepare-erp-regression-certification dentro del entorno autorizado.
- Para seleccionar una app Android usa android-project-entry. Para Docker usa build-docker-infrastructure. Para expedientes del orquestador local o de Software Factory usa requirement-delivery. Una petición común no requiere crear un expediente externo.
- Usa solo procedimientos pertinentes y disponibles. Fuera del ERP sigue el stack local. Conserva los controles de invocación explícita y autorización de operaciones externas. La delegación por sí sola no autoriza commits, publicación, despliegues, accesos remotos, limpieza ni operaciones sobre datos reales.

## Automatización local

El hook posterior a la edición compara las habilidades compartidas desde la raíz. Si cambias una, sincroniza su par y revisa el resultado. Las pruebas de aplicación se ejecutan por fase. Conserva la configuración local de permisos y MCP de cada herramienta. Evita copiar conexiones del curso, secretos o datos de producción.
