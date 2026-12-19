---
name: plan-sdd
description: Convierte una especificación SDD en un plan por fases con verificaciones independientes.
---

Lee docs/SDD.md, la spec y las reglas locales. Identifica dependencias, contratos y repositorios afectados. Cubre cada CA al menos una vez. Para cada fase indica entregable observable, archivos, prueba que debería fallar antes, comando de verificación, resultado esperado y reversión si aplica. Usa docs/plans/_plantilla.md. Distingue propuesta de aprobación y guarda el plan en docs/plans/<nombre>.md. Respeta las fases autorizadas. Planificar por sí solo no inicia la implementación.
