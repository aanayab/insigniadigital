---
name: tests-no-regresion
description: Deriva pruebas de aceptación y regresión desde la spec SDD sin consultar la implementación.
---

Lee la spec y los contratos públicos, configuración de pruebas y ejemplos de pruebas, sin abrir código de producción ni el diff del implementador. Vincula cada CA a una prueba identificable. Incluye un caso límite y uno de rechazo cuando proceda. Usa datos sintéticos y dobles de servicios externos. Modifica solo pruebas y fixtures. Ejecuta la prueba focalizada si es viable. Registra el fallo esperado previo y separa errores de entorno. Para legado, caracteriza primero el comportamiento vigente que deba preservarse.
