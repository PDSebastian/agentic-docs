# agentic-docs

Înveți să lucrezi agentic: transformi în unelte AI ce ai învățat deja și le folosești ca să construiești `agentic-online-school` și `agentic-online-library`.

**Regula:** iei ceva ce ai învățat și îl transformi într-o unealtă în `agentic-toolkit`. O aplici de două ori: întâi în school, apoi în library, într-o sesiune nouă, cu un prompt de un rând. Dacă la library a trebuit să explici ceva în plus, repari unealta. Pașii sunt în `PASI.md`.

## Reguli de lucru

1. Nu scrii cod de mână: îl cere sesiunea ta lui Claude, iar cine scrie nu validează.
2. Fiecare pas pe ramura lui (`feat/<unealtă>`), cu PR; niciodată direct pe `main` sau pe `master`.
3. Un commit pe pas, în engleză, Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`), fără `Co-Authored-By`.
4. „Gata când” se dovedește prin rulare: lipești în PR output-ul (`mvn test`, `npm run build`, `curl`), nu doar commit-ul.

## Uneltele (23)

- **Skill-uri (13):** `spring-config-secrets`, `jpa-entity`, `flyway-migration`, `spring-endpoint`, `spring-error-handling`, `jwt-auth`, `spring-permissions`, `spring-integration-tests`, `dockerfile`, `compose-service`, `nginx-gateway`, `angular-component`, `angular-http-service`
- **Agenți (4):** `security-reviewer`, `ops-builder`, `tester`, `angular-builder`
- **Workflow-uri (2):** `feature-api`, `feature-fullstack`
- **Hook-uri (4):** `guard-migrations`, `guard-secrets`, `guard-git`, `guard-build`
