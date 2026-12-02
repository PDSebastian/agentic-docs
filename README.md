# Curs agentic — ce ai de făcut

Scopul: înveți să lucrezi agentic. Nu scrii cod de mână; agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Începi în proiectul tău**, `solar-sync-broker`, unde știi tot: un endpoint din planul tău, prin prompt; apoi al doilea. Ce ai repetat devine unealtă AI.
2. **Aceeași unealtă o folosești în celelalte aplicații:** `agentic-online-school`, apoi `agentic-online-library`. `agentic-online-shop` e modelul, doar de citit. Ce e general intră în unealtă; convențiile rămân în `CLAUDE.md`-ul fiecărui proiect. O unealtă nefolosită în celelalte aplicații nu e gata; dacă într-una nu se poate încă, pasul spune de ce și când revine.
3. **Agentul lucrează doar pe ce știi tu.** O noțiune nouă se predă întâi: pasul care o folosește începe cu „Înainte: lecția …” și nu-l începi până n-ai făcut lecția cu profesorul. Agentul nu aduce niciodată el o tehnologie nouă.
4. **Uneltele cresc mai repede decât tehnologia:** skill → subagent → hook → workflow → plugin, cât timp codul de sub ele e din ce știi.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat. Exemplu al tău: descrierea PR #3 spune „adaug `maven-failsafe-plugin`, CI rulează `mvn verify`”, iar ultimul commit al PR-ului (`9494b76`) scoate failsafe și rulează `mvn test`.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa (`agentic-docs`) nu se dă agentului: conține greșelile plantate. Stă în afara folderului de lucru; promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce faci | Unealta care iese | Scoasă din | Folosită în | Pe ce știi? |
|---|---|---|---|---|---|
| start | folderul de lucru, hărțile | harta `CLAUDE.md` | — | fiecare proiect are harta lui | da |
| A | planul tău F1: `GET /auth/me`, `POST /users` | skill `spring-endpoint` → subagent `reviewer` | `solar-sync-broker` | school, library (B, C) · planul tău F2 | da |
| B | F1 în school și library, partea 1: migrare, entitate, repository, servicii + teste unit | — (uneltele din A, completate) | — | — | da |
| C | restul F1: controller + erori; apoi `*IT` | — | — | — | după lecțiile „`ProblemDetail` + `@WebMvcTest`” și `spring-testcontainers` |
| F2 (al tău) | planul tău F2, „Casa cu bateria ei”: a doua migrare | hook `guard-migrations` | `solar-sync-broker` | school, library | după `spring-flyway`, ex. 4–8 |
| F2 (school, library) | `Teacher` / `Author` + căutarea paginată | skill `paginated-search` | school (la tine nu există liste paginate) | library · la tine, când contractul are una | după lecțiile de paginare și many-to-many |
| mai departe | planul tău F3–F5 | subagenți `builder` + `tester` → workflow | `solar-sync-broker` | school, library | da |
| apoi | Keycloak · client + Playwright · nginx · MCP · RAG | hook-urile rămase · plugin + review în CI | — | — | fiecare după lecția ei |

Ultimele două rânduri sunt orientative; se fixează când ajungi la ele.

## Ce știi → ce e nou

| Pas | Tehnologie nouă | Unealtă AI nouă | Dificultate |
|---|---|---|---|
| start | — | — | 1/5 |
| A | — (CRUD command/query, JWT + `@PreAuthorize`, Mockito, MockMvc pe H2 cu login real) | skill scos din ce ai repetat, probat cu o greșeală plantată; subagent care doar citește | 2/5 |
| B | — (Flyway V1, JPA, Mockito; Boot 4.1 din lecția `spring-flyway`) | — (aceleași unelte pe alt proiect: le completezi) | 2/5 |
| C | **NOU** `ProblemDetail` + `@WebMvcTest`; **NOU** Testcontainers | — | 3/5 |
| F2 (al tău) | **NOU** a doua migrare, peste date existente | hook care blochează (ale tale ratează `git -C` sau doar avertizează) | 3/5 |
| F2 (school, library) | **NOU** `Pageable` + `Specification`; **NOU** many-to-many | — (al doilea skill, scos din school) | 4/5 |
| mai departe | — | subagenți care scriu; **nou** workflow | 4/5 |
| apoi | **NOU** Keycloak, Playwright, nginx în compose, MCP, RAG | **nou** plugin, review în CI | 5/5 |

## Lecții de predat înainte

Fiecare se ține cu profesorul înainte de pasul ei. Căile sunt în `mycodeschool-lessons`.

| Pasul | Lecția | De ce e nevoie | Există? |
|---|---|---|---|
| C.1 | erori cu `ProblemDetail` + teste `@WebMvcTest` | school și library cer `detail` și teste pe stratul web; tu ai `ApiErrorResponse` și `@SpringBootTest` + MockMvc | de construit (`java/spring/spring-testing/` e gol) |
| C.2 | `java/spring/spring-testcontainers` | `*IT` pe MySQL real; la tine testele rulează pe H2 | da, cu `VERIFICAT.txt`; nelivrată ție |
| F2 (al tău) | `java/spring/spring-flyway`, ex. 4–8 | a doua migrare, migrarea care pică; ai făcut ex. 1–3 | da, cu `VERIFICAT.txt`; o ai |
| F2 (school) | paginare cu `Pageable` + `Specification` | în codul tău nu există | de construit (`Pageable` apare doar în `spring-data-jpa-one-model`; `Specification` nicăieri) |
| F2 (library) | many-to-many | în codul tău nu există `@ManyToMany` | de construit (`java/spring/spring-data-jpa/spring-data-jpa-manny-to-manny/` e gol) |
| Keycloak | `java/spring/spring-security/spring-security-keycloak` | ai doar JWT propriu | da, cu `VERIFICAT.txt` |
| client | Playwright pe Angular | nu ai Playwright | `javascript/playwright/` există, fără `VERIFICAT.txt`, nu pe Angular |
| compose | `devops/nginx` | ai făcut doar lecția veche, cu nginx pe host | da, cu `VERIFICAT.txt` |
| MCP · RAG | server MCP în Spring AI · RAG | noi | de construit (`java/ai-developer-java/mcp/` și `rag/` sunt goale) |
| workflow · plugin | `claude-ai/workflows` · `claude-ai/plugins` | unelte AI pe care nu le ai | workflows: de construit (gol) · plugins: da, cu `VERIFICAT.txt` |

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
  agentic-docs\              fișa asta, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei.

## Ce ai deja

- 10 skill-uri, 4 agenți, 2 hook-uri Python, CI de validare. Rămân cum sunt; fiecare e reluată la pasul unde apare nevoia ei: `new-spring-feature` → `spring-endpoint` (A.3), `spring-reviewer` → `reviewer` (A.4), hook-urile (de la F2: `guard.py` ratează `git -C <folder> …`, iar `secret_scan.py` rulează după scriere, deci nu blochează), `test-writer`, `angular-helper`, `devops-helper` mai târziu.
- Două piese pe aceeași sarcină nu rămân: una singură, cu `git mv`.
- Dacă un skill vechi îți strică un pas (se încarcă și spune altceva decât `CLAUDE.md`-ul proiectului), îi pui prin prompt `disable-model-invocation: true` în frontmatter și îl notezi în PR. Atât, până la pasul lui.

## Windows

- Git Bash pentru toate comenzile; `mvn`, nu `mvnw`; Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- MySQL-ul din `solar-sync-broker` și cel din `agentic-online-school` folosesc același port (3307): unul singur pornit.
