# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

See also `AGENTS.md` (repository guidelines) and `README.md` (in Spanish).

## Overview

This is the Insignia Digital website. It has two parts:

- `site/`: a cleaned static export of the former WordPress site. It has no PHP, database or runnable WordPress.
- `contact-api/`: a Spring Boot 3.5 / Java 21 service. It receives the homepage contact form and sends it by SMTP. It stores nothing.

Compose, Nginx and routing live in the private repo under `../inow3b-infra/QAS/insigniadigital/` and `../inow3b-infra/PROD/insigniadigital/`. Don't add them here. `contact-api/Dockerfile` stays in this repo.

## Commands

Run Maven from `contact-api/` with JDK 21:

```bash
mvn test                                                     # full integration suite
mvn test -Dtest=ContactApiIntegrationTest#limitsTheSixthAttemptFromTheSameAddress   # single test
mvn package                                                  # tests + executable JAR in target/
set -a; source ../.env; set +a; mvn spring-boot:run          # run API on :8080 (needs .env copied from .env.example)
```

Without SMTP credentials the API still starts and passes health checks (`/actuator/health`). A real submission then returns `502 {"status":"unavailable"}`.

Preview the static site from the repo root with `python3 -m http.server 8000 --directory site`. That server only serves static files, so `/api/contact` won't work there. To test the form end to end, use the local stack described in `../inow3b-infra/docs/insigniadigital/README.md`, which serves the site and the API from the same origin.

No linter or formatter is configured.

## How the contact form works

1. `site/index.html` still contains the original WPForms markup (form id `wpforms-form-71`, fields `wpforms-71-field_*`). It loads `/assets/contact-form.css` and `/assets/contact-form.js`.
2. `contact-form.js` intercepts the submit in the capture phase and calls `stopImmediatePropagation`, so WPForms' own handlers never run. It sends JSON `{firstName, lastName, email, message, website}` to same-origin `POST /api/contact`. `website` is the hidden honeypot field (`field_4`). The script then shows a Spanish status message based on the HTTP status: 200 with `status: "sent"`, 400, 429, or anything else.
3. In `ContactController`, the steps run in this order:
   - Bean validation runs first. A failure returns `400 {"status":"invalid","errors":{field:"invalid"}}` from `ApiExceptionHandler` and doesn't use up a rate-limit attempt.
   - The rate limiter runs next. It keys on the `X-Contact-Client-IP` header, which the reverse proxy sets (trimmed, capped at 64 chars). Without that header it falls back to `remoteAddr`. Going over the limit returns `429 rate_limited`.
   - If the honeypot field is filled, the API returns a fake `200 sent` without sending mail.
   - Otherwise `ContactService` sends a `SimpleMailMessage`.
4. `ContactService` strips CR/LF from the name and email before they reach headers (subject, reply-to) to prevent header injection. The user's email goes in `Reply-To`, never in `From`.
5. `ContactRateLimiter` is an in-memory fixed window per client key (`ConcurrentHashMap`), cleaned up by a `@Scheduled` task. Its state lives in one process, so it resets on restart and isn't shared between replicas. A package-private constructor takes a `Clock` for tests.
6. Every `MailException` becomes `502 unavailable` without exposing details.

If you change the response `status` strings or HTTP codes, update `contact-form.js` too: the frontend depends on them.

Configuration comes from environment variables bound through `application.yml` into the `ContactProperties` record (prefix `contact`): `SMTP_*`, `CONTACT_SENDER`, `CONTACT_RECIPIENT`, `CONTACT_RATE_LIMIT_ATTEMPTS`, and `CONTACT_RATE_LIMIT_WINDOW` (an ISO-8601 duration). Tests use `src/test/resources/application.yml` with fake SMTP values.

## Testing notes

- `ContactApiIntegrationTest` is a single `@SpringBootTest` + MockMvc class. It replaces `JavaMailSender` with `@MockitoBean`. Mockito uses `mock-maker-subclass` (set in `src/test/resources/mockito-extensions`).
- The Spring context, and therefore the rate limiter state, is shared across tests. Each test uses its own `X-Contact-Client-IP` (198.51.100.x). Give new tests a new IP so they don't hit each other's limits.
- When you change submission logic, cover validation, the honeypot, rate limits and mail failures. Name test methods after the observable behavior, e.g. `sendsAValidContactWithSafeEnvelope`.

## Conventions

- Java packages under `mx.com.insigniadigital.contact`: `web` holds HTTP handling, `service` business logic, `model` request and response records, and `config` configuration.
- Use four-space indentation everywhere. JavaScript uses double quotes; CSS classes use kebab-case.
- Edit only `site/assets/` for form behavior and styles. Don't reformat the exported HTML or the bundled assets under `site/wp-content/` and `site/wp-includes/`.
- The site uses `favicon.png`, because the original `favicon.ico` and `favicon.gif` were empty.
- Commit subjects are short, in Spanish, in the present tense, and may start with a conventional prefix, e.g. `fix: elimina marcador predictivo del menú`. Main branch is `master`; work happens on `qas`.

<!-- sdd-compartido-v1 -->
## Desarrollo guiado por especificaciones

Para funcionalidades y cambios de comportamiento, lee `docs/SDD.md`. Usa la spec de `docs/specs/` como contrato, el plan por fases de `docs/plans/` y la evidencia de `docs/reports/`. Si retomas trabajo, revisa Estado antes de editar. Mantén las reglas específicas del proyecto. Usa pruebas derivadas del contrato antes de implementar y verifica cada criterio al cerrar la fase.

Habilidades en `.claude/skills/` y roles en `.claude/agents/`. Para cambios pequeños sin impacto funcional, aplica verificaciones proporcionales.

<!-- sdd-auto-v1 -->
## Delegación automática

Ante cada requerimiento de desarrollo, usa automáticamente las habilidades locales aplicables y delega en subagentes especializados. Lanza en paralelo las tareas independientes en el mismo turno, sin pedir nombres ni confirmación para delegar. Solo el coordinador reparte tareas. Los subagentes no delegan. Lee la sección de coordinación en `docs/SDD.md` y, si existe, el catálogo `docs/Agentes-SDD.md`. Respeta el alcance del usuario, las restricciones de cada herramienta y los permisos del proyecto.

## Credenciales locales para tareas autorizadas

Si una tarea necesita autenticación, conserva el llavero o el mecanismo ya configurado. Si el proyecto está en su workspace habitual, puedes usar `../.env.agents.local` desde la raíz del repositorio. Confirma primero que la carpeta superior sea el workspace esperado y que el archivo pertenezca al usuario y tenga permisos privados. Nunca muestres su contenido ni pidas secretos en el chat. Si falta un dato, indica únicamente la clave y la ruta.

Usa un proceso local que seleccione solo las claves necesarias, ignore líneas vacías y comentarios y separe cada línea en el primer `=` sin interpretar el valor. Omite valores vacíos. No ejecutes el archivo ni lo cargues globalmente. Pasa los valores solo al proceso autorizado, sin argumentos visibles, trazas, registros ni artefactos. Verifica el destino y el ambiente antes de usarlos. Las credenciales no conceden permisos adicionales. No incluyas el archivo en Git, paquetes o contextos de construcción.
