---
name: verificar-sdd
description: Contrasta una fase implementada con sus criterios SDD y documenta pruebas, regresión y revisión.
---

Lee docs/SDD.md, spec, plan y cambios. Ejecuta comprobaciones pertinentes en entorno aislado. Contrasta cada CA con resultados reales y comprueba el flujo observable cuando sea viable. Revisa contratos, permisos, errores, compatibilidad, datos y efectos secundarios. Distingue revisión propia de independiente. Usa docs/reports/_plantilla.md en docs/reports/<nombre>.md. Conserva el historial por fase. Anota pasos reproducibles, estado y riesgos sin secretos. Actualiza Estado en la spec con el siguiente paso. Evita declarar aprobado si falta evidencia.
