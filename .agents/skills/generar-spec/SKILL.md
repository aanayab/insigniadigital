---
name: generar-spec
description: Redacta una especificación SDD antes de implementar una funcionalidad o un cambio de comportamiento.
---

Identifica el proyecto dueño y lee su contexto y docs/SDD.md. Reutiliza requisitos existentes. Pregunta solo por decisiones pendientes, hasta cinco preguntas. Deriva un nombre breve en kebab-case y comprueba si existe una spec relacionada.
Usa docs/specs/_plantilla.md para escribir docs/specs/<nombre>.md en español. Conserva acuerdos previos. Numera CA-01, CA-02… y especifica datos de entrada, acción y resultado observable, incluyendo errores o límites relevantes. Aclara supuestos y exclusiones. Entrega la ruta y los criterios. En esta etapa escribe únicamente la spec.
