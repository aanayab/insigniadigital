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
