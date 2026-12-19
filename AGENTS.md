# Repository Guidelines

## Project Structure

- `site/` contains the static WordPress export. The homepage is `site/index.html`. Edit the custom form behavior and styles in `site/assets/contact-form.js` and `contact-form.css`. Avoid reformatting exported HTML or bundled assets under `site/wp-content/`.
- `contact-api/` contains the Java 21 Spring Boot application. Under `src/main/java/mx/com/insigniadigital/contact/`, keep HTTP handling in `web`, business logic in `service`, request and response types in `model`, and configuration in `config`. Tests mirror the package under `src/test/java/`.
- The private infrastructure repository (`../inow3b-infra/QAS/insigniadigital/` and `../inow3b-infra/PROD/insigniadigital/`) manages Compose, Nginx, and routing. The API Dockerfile stays in `contact-api/`.

## Build, Test, and Run Locally

From the repository root, run `python3 -m http.server 8000 --directory site` to preview the site at `http://localhost:8000`. This serves static files only. For end-to-end form checks, use the infrastructure stack so `POST /api/contact` reaches the API on the same origin.

Run Maven commands from `contact-api/` with JDK 21.

- `mvn test` runs the integration suite.
- `mvn package` runs tests and builds the executable JAR in `target/`.
- `mvn spring-boot:run` starts the API. For SMTP delivery, copy the root `.env.example` to `.env` and export its variables as shown in `README.md`. Never commit credentials.

## Coding Style

Use four spaces in Java, JavaScript, and CSS. Use PascalCase for Java classes and camelCase for methods and variables. Follow the existing JavaScript double quotes and kebab-case CSS classes. No project-wide formatter or linter is configured.

## Testing Guidelines

Follow `ContactApiIntegrationTest` with JUnit 5, MockMvc, and Mockito. Name integration classes `*IntegrationTest` and methods after observable behavior, such as `sendsAValidContactWithSafeEnvelope`. Mock `JavaMailSender`. Cover validation, honeypot handling, rate limits, and mail failures when changing submission logic. No numeric coverage threshold is configured.

## Commits and Pull Requests

Use short Spanish commit subjects in the present tense, as in `fix: elimina marcador predictivo del menú`. History also includes unprefixed subjects. In pull requests, describe the change, link any related issue, list checks performed, and include screenshots for visible site changes.

<!-- sdd-compartido-v1 -->
## Desarrollo guiado por especificaciones

Para funcionalidades y cambios de comportamiento, lee `docs/SDD.md`. Usa la spec de `docs/specs/` como contrato, el plan por fases de `docs/plans/` y la evidencia de `docs/reports/`. Si retomas trabajo, revisa Estado antes de editar. Mantén las reglas específicas del proyecto. Usa pruebas derivadas del contrato antes de implementar y verifica cada criterio al cerrar la fase.

Habilidades en `.agents/skills/` y roles en `.codex/agents/`. Para cambios pequeños sin impacto funcional, aplica verificaciones proporcionales.

<!-- sdd-auto-v1 -->
## Delegación automática

Ante cada requerimiento de desarrollo, usa automáticamente las habilidades locales aplicables y delega en subagentes especializados. Lanza en paralelo las tareas independientes en el mismo turno, sin pedir nombres ni confirmación para delegar. Solo el coordinador reparte tareas. Los subagentes no delegan. Lee la sección de coordinación en `docs/SDD.md` y, si existe, el catálogo `docs/Agentes-SDD.md`. Respeta el alcance del usuario, las restricciones de cada herramienta y los permisos del proyecto.

## Credenciales locales para tareas autorizadas

Si una tarea necesita autenticación, conserva el llavero o el mecanismo ya configurado. Si el proyecto está en su workspace habitual, puedes usar `../.env.agents.local` desde la raíz del repositorio. Confirma primero que la carpeta superior sea el workspace esperado y que el archivo pertenezca al usuario y tenga permisos privados. Nunca muestres su contenido ni pidas secretos en el chat. Si falta un dato, indica únicamente la clave y la ruta.

Usa un proceso local que seleccione solo las claves necesarias, ignore líneas vacías y comentarios y separe cada línea en el primer `=` sin interpretar el valor. Omite valores vacíos. No ejecutes el archivo ni lo cargues globalmente. Pasa los valores solo al proceso autorizado, sin argumentos visibles, trazas, registros ni artefactos. Verifica el destino y el ambiente antes de usarlos. Las credenciales no conceden permisos adicionales. No incluyas el archivo en Git, paquetes o contextos de construcción.
