# Curs agentic — ce ai de făcut

Scopul: înveți să lucrezi agentic. Nu scrii cod de mână; agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`, `PASI-2.md`, `PASI-3.md`, `PASI-4.md`.

## Cum merge

1. **Începi în proiectul tău**, `solar-sync-broker`, unde știi tot: un endpoint din planul tău, prin prompt; apoi al doilea. Ce ai repetat devine unealtă AI.
2. **Aceeași unealtă o folosești în celelalte aplicații:** `agentic-online-school`, apoi `agentic-online-library`. `agentic-online-shop` e modelul, doar de citit. Ce e general intră în unealtă; convențiile rămân în `CLAUDE.md`-ul fiecărui proiect. O unealtă nefolosită în celelalte aplicații nu e gata; dacă într-una nu se poate încă, pasul spune de ce și când revine.
3. **Agentul lucrează doar pe ce știi tu.** O noțiune nouă se predă întâi: pasul care o folosește începe cu „Înainte: lecția …” și nu-l începi până n-ai făcut lecția cu profesorul. Agentul nu aduce niciodată el o tehnologie nouă.
4. **Uneltele cresc mai repede decât tehnologia:** skill → subagent → hook → workflow → plugin + review în CI → MCP, cât timp codul de sub ele e din ce știi. Ținta: sesiunea ta principală dă un feature unui workflow și verifică.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat. Exemplu al tău: descrierea PR #3 spune „adaug `maven-failsafe-plugin`, CI rulează `mvn verify`”, iar ultimul commit al PR-ului (`9494b76`) scoate failsafe și rulează `mvn test`.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa (`agentic-docs`) nu se dă agentului: conține greșelile plantate. Stă în afara folderului de lucru; promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

Întâi tot ce poți face fără nicio lecție, apoi ce se deschide cu fiecare lecție.

| Pas (fișa) | Ce faci | Unealta care iese | Scoasă din | Folosită în | Pe ce știi? |
|---|---|---|---|---|---|
| start (`PASI`) | folderul de lucru, hărțile | harta `CLAUDE.md` | — | fiecare proiect are harta lui | da |
| A | planul tău F1: `GET /auth/me`, `POST /users` | skill `spring-endpoint` → subagent `reviewer` | `solar-sync-broker` | school, library · planul tău F2 | da |
| B | F1 în school și library, partea 1 | — (uneltele din A, completate) | — | — | da |
| D (`PASI-2`) | închizi F1 din plan; gărzile | hook-uri `guard-git`, `guard-secrets` | regulile încălcate până aici; `guard.py`, `secret_scan.py` | school, library | da |
| P (`PASI-3`) | trusa ca plugin; review pe fiecare PR | plugin `agentic-toolkit` → review în CI | trusa | toate trei | da |
| F2.1, F2.2 (`PASI`) | planul tău F2: a doua migrare | hook `guard-migrations` | `solar-sync-broker` | school, library | după `spring-flyway`, ex. 4–8 |
| E (`PASI-2`) | planul tău F3 | subagenți `builder`, `tester` | `solar-sync-broker` | planul tău F4 · school F2 partea 1 · library: la C.1 | da, după F2.1 |
| G | planul tău F4, F5 | workflow `feature-az` | `solar-sync-broker` | F5 · school, library la primul pas care se deschide | da |
| H | livrarea F1–F5 pe EC2 | subagent `ops-builder` | `solar-sync-broker` | school, library: la compose + nginx | da |
| U (`PASI-3`) | U1 din planul tău, partea 1 | skill `angular-screen`, subagent `client-builder` | `solar-sync-broker` | school, library: la client | da, după F4 |
| C (`PASI`) | restul F1 în school și library | — | — | — | după lecțiile „`ProblemDetail` + `@WebMvcTest`” și `spring-testcontainers` |
| F2.3 (`PASI`) | `Teacher` / `Author` + căutarea paginată | skill `paginated-search` | school (la tine nu există liste paginate) | library · la tine, când contractul are una | după lecțiile de paginare și many-to-many |
| L (`PASI-2`) | planul tău F6, F7, F8 | — | — | — | după `spring-testcontainers`, logare, metrici |
| V (`PASI-3`) | U1 partea 2, testul Playwright, UI-ul pe EC2 | — | — | — | după Angular rutare + interceptor, Playwright, `devops/nginx` |
| K (`PASI-4`) | school și library: Keycloak, proprietar, reguli, client, compose, MCP, RAG | skill-uri `keycloak-resource-server`, `business-rules`, `compose-stack` · workflow `ecran-az` · Claude Code ca client MCP | school | library · la tine, când planul ajunge acolo | fiecare după lecția ei |

F9–F17 și U2–U4 din planul tău nu au încă pași: lecțiile lor nu există.

## Ce știi → ce e nou

| Pas | Tehnologie nouă | Unealtă AI nouă | Dificultate |
|---|---|---|---|
| start | — | — | 1/5 |
| A | — (CRUD command/query, JWT + `@PreAuthorize`, Mockito, MockMvc pe H2 cu login real) | skill scos din ce ai repetat, probat cu o greșeală plantată; subagent care doar citește | 2/5 |
| B | — (Flyway V1, JPA, Mockito; Boot 4.1 din lecția `spring-flyway`) | — (aceleași unelte pe alt proiect: le completezi) | 2/5 |
| D | — | hook care chiar blochează (ale tale ratează `git -C` sau doar avertizează) | 2/5 |
| P | — (GitHub Actions și secretele le știi) | **nou** plugin; **nou** review în CI | 3/5 |
| F2.1, F2.2 | **NOU** a doua migrare, peste date existente | hook pe migrările comise | 3/5 |
| E | — | subagenți care scriu; tu doar orchestrezi | 3/5 |
| G | — | **nou** workflow | 4/5 |
| H | — (Docker, compose, pipeline, EC2) | subagent restrâns la ops | 3/5 |
| U | — (standalone, signal-uri, `HttpClient`, token pus de mână) | skill de ecran, subagent de client | 3/5 |
| C, F2.3 | **NOU** `ProblemDetail` + `@WebMvcTest`; Testcontainers; `Pageable` + `Specification`; many-to-many | — | 4/5 |
| L, V | **NOU** logare structurată; metrici; rutare + interceptor; Playwright; nginx în compose | — | 4/5 |
| K | **NOU** Keycloak; blocare pe rând; login OIDC; MCP; RAG | **nou** Claude Code ca client MCP | 5/5 |

## Lecții de predat înainte

Fiecare se ține cu profesorul înainte de pasul ei. Căile sunt în `mycodeschool-lessons`.

| Pasul | Lecția | De ce e nevoie | Există? |
|---|---|---|---|
| F2.1 | `java/spring/spring-flyway`, ex. 4–8 | a doua migrare, migrarea care pică; ai făcut ex. 1–3 | da, cu `VERIFICAT.txt`; o ai |
| C.2 · L.1 | `java/spring/spring-testcontainers` | `*IT` pe MySQL real; la tine testele rulează pe H2 | da, cu `VERIFICAT.txt`; nelivrată ție |
| C.1 | erori cu `ProblemDetail` + teste `@WebMvcTest` | school și library cer `detail` și teste pe stratul web; tu ai `ApiErrorResponse` și `@SpringBootTest` + MockMvc | de construit (`java/spring/spring-testing/` e gol) |
| F2.3 (school) | paginare cu `Pageable` + `Specification` | în codul tău nu există | de construit (`Pageable` apare doar în `spring-data-jpa-one-model`; `Specification` nicăieri) |
| F2.3 (library) | many-to-many | în codul tău nu există `@ManyToMany` | de construit (`java/spring/spring-data-jpa/spring-data-jpa-manny-to-manny/` e gol) |
| K.1 | `java/spring/spring-security/spring-security-keycloak` | ai doar JWT propriu | da, cu `VERIFICAT.txt` |
| V.3 · K.5 | `devops/nginx` | ai făcut doar lecția veche, cu nginx pe host | da, cu `VERIFICAT.txt` |
| V.1 · K.4 | Angular: rutare + interceptor | în codul tău nu există rute și nici interceptor | de construit (`javascript/angular/` are `angular-api-calls` și `user-management-api`, verificate, fără rutare) |
| V.2 · K.4 | Playwright | nu ai Playwright | `javascript/playwright/` există, fără `VERIFICAT.txt`, nu pe Angular |
| K.4 | login OIDC cu PKCE în Angular | nou | de construit |
| K.3 | tranzacții și blocare pe rând (`@Lock`) | în codul tău nu există | de construit |
| L.2 · L.3 | logare structurată · Micrometer + Prometheus + Grafana | noi | de construit |
| K.6 · K.7 | server MCP în Spring AI · RAG | noi | de construit (`java/ai-developer-java/mcp/` și `rag/` sunt goale) |

Uneltele AI (hook, subagent, workflow, plugin) nu au lecție înainte: le înveți din pași. Dacă vrei una, `claude-ai/plugins` există și e verificată; `claude-ai/workflows` e gol.

## Pe disc

```
mycode\
  projects\                  folderul de lucru = repo-ul agentic-toolkit; Claude pornește mereu de aici
    CLAUDE.md  .gitignore  .gitattributes  .claude\
    solar-sync-broker\       proiectul tău, cu CLAUDE.md-ul lui
    agentic-online-shop\     modelul, doar de citit
    agentic-online-school\   de construit, cu CLAUDE.md-ul lui
    agentic-online-library\  de construit, cu CLAUDE.md-ul lui
  proiecte-vechi\            online-school\, online-shop\ (mutate la start)
  agentic-plugins\           trusa ca plugin (de la P.1)
  agentic-docs\              fișa asta, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei.

## Ce ai deja

- 10 skill-uri, 4 agenți, 2 hook-uri Python, CI de validare. Rămân cum sunt; fiecare e reluată la pasul unde apare nevoia ei: `new-spring-feature` → `spring-endpoint` (A.3), `spring-reviewer` → `reviewer` (A.4), `guard.py` → `guard-git` și `secret_scan.py` → `guard-secrets` (D.2), `test-writer` → `tester` (E.3), `devops-helper` → `ops-builder` (H.1), `angular-helper` → `client-builder` (U.3), `docker-ci-check` → `compose-stack` (K.5), `validate-toolkit.yml` → în plugin (P.1).
- Două piese pe aceeași sarcină nu rămân: una singură, cu `git mv`.
- Dacă un skill vechi îți strică un pas (se încarcă și spune altceva decât `CLAUDE.md`-ul proiectului), îi pui prin prompt `disable-model-invocation: true` în frontmatter și îl notezi în PR. Atât, până la pasul lui.

## Windows

- Git Bash pentru toate comenzile; `mvn`, nu `mvnw`; Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- MySQL-ul din `solar-sync-broker` și cel din `agentic-online-school` folosesc același port (3307): unul singur pornit.
