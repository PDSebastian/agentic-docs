# Curs agentic — ce ai de făcut

Scopul: înveți să scoți unelte AI (skill-uri, subagenți, hook-uri) dintr-un proiect care le are deja și să le folosești în proiectele tale. Le scoți din `agentic-online-shop` și le folosești în `solar-sync-broker`, `agentic-online-school` și `agentic-online-library`. La primele unelte ți se spune ce scoți; apoi primești doar problema și alegi tu unealta. Nu scrii cod de mână; agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Fiecare pas spune ce scoatem și de ce.** „Acum scoatem X din `agentic-online-shop`, pentru că vrem să-l folosim la Y în school și library.” Y e ce ar merge prost fără unealtă.
2. **Unealta o scoți din model.** `agentic-online-shop` are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești (`git -C agentic-online-shop show --stat <commit>`). Din exemplul potrivit ceri lui Claude unealta.
3. **O folosești în `agentic-online-school`, apoi în `agentic-online-library`.** O unealtă e gata doar după ce a mers în amândouă. Ce ai explicat în plus în library față de school lipsește din unealtă: o repari pe ea.
4. **Unealta descrie procesul; convențiile vin din proiect.** Pachetele, forma erorilor, baza testelor și versiunile stau în `CLAUDE.md`-ul fiecărui proiect, nu în unealtă.
5. **Agentul lucrează doar pe ce știi tu.** Pașii care cer o lecție încep cu „Înainte: lecția …”: nu-i începi până n-ai făcut lecția cu Bogdan. Ce din model cere ceva ce n-ai învățat încă (Keycloak, `ProblemDetail`, Testcontainers) nu intră în unealtă. Agentul nu aduce niciodată el o tehnologie nouă.
6. **Modelul nu se modifică.** Îl citești, nu scrii în el.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat. Exemplu al tău: descrierea PR #3 din `solar-sync-broker` spune „adaug `maven-failsafe-plugin`, CI rulează `mvn verify`”, iar ultimul commit al PR-ului (`9494b76`) scoate failsafe și rulează `mvn test`.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa (`agentic-docs`) nu se dă agentului: conține greșelile de pus la probă. Stă în afara folderului de lucru; promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

De la pasul 7 încolo, numele uneltei e răspunsul pe care îl verifică „Gata când”: îl afli abia după ce ai ales tu.

| Pas | Ce scoți / ce faci | Din (model) | Unde o aplici |
|---|---|---|---|
| Pregătirea | hărțile `CLAUDE.md` | — (nu vin din model: le scrii pentru folderul tău) | trusa, solar |
| 1 | skill `spring-endpoint` | `dba80c1`, `7d8ddc7`, `3be7d84`, `74f6ad7` | solar (`POST /api/v1/users`), school (`Course`), library (`Book`) |
| 2 | subagent `reviewer` | `deff11d`, `6834631`, `74f6ad7`, `dba80c1` | solar (cele 14 `hasAuthority`), school, library |
| 3 | garda de secrete (tipul îl alegi tu) | `9642335`, `.gitignore`, `.env.example` | solar (`application.yml`), library (`.env`) |
| 4 | garda de git (tipul îl alegi tu) | — (modelul n-are una; din `guard.py`) | solar, school |
| 5 | lecția `spring-flyway` ex. 4–8 | — | `spring-flyway` |
| 6 | închizi F1, un singur `V1__schema.sql` (doar sarcina) | — | solar, PR #5 |
| 7 | garda de migrări | `db/migration` V1–V6, `1ca15cc` | solar F2, school, library |
| 8 | subagent `builder` | `beb30ce`, `6cf0417` | solar F3, school F2 partea 1 |
| 9 | subagent `tester` (doar problema) | commit-urile doar de teste | solar F3, school F2 partea 1 |
| 10 | workflow `feature-az` (doar sarcina) | — (lanțul tău din F4) | solar F4, F5 |
| 11 | subagent `ops-builder` | `76aed66`, `a7810a6`, `f246249`, `c047bec`, `9642335` | solar, livrarea F1–F5 |
| 12 | skill `angular-screen` (după `angular-api-calls` 8a–8e) | `63a9765` | solar U1: login, Casa mea, comandă |
| 13 | subagent `client-builder` (doar sarcina) | — | solar U1: istoric |
| 14 | plugin `agentic-toolkit` (după `claude-ai/plugins`) | — | toate trei |
| 15 | review în CI (doar problema) | `290a49c` | solar, school, library |
| 16 | F1 partea 2 (după `ProblemDetail`) | `3be7d84` | school, library |
| 17 | teste pe MySQL real (după `spring-testcontainers`) | `382220a` | solar F6, school, library |
| 18 | căutarea paginată (după paginare + many-to-many) | `fa2861d`, `c91fe80` | school, library F2 |
| 19 | Keycloak (după `spring-security-keycloak`) | `1ca15cc`, `0aa7f9f`, `3cf4c9e` | school, library F3a |
| 20 | „doar ale mele” | `6cf0417` | school, library F3b; solar |
| 21 | înscrieri, împrumuturi (după tranzacții + `@Lock`) | `6cf0417` | school, library F4 |
| 22 | U1 cu rute + Playwright (după lecțiile Angular) | — | solar U1 |
| 23 | clientul school / library (după OIDC + PKCE) | `63a9765`, `5fd4b0d` | school, library U-a, U-b |
| 24 | nginx ca intrare unică (după `devops/nginx` terminată) | `0aa7f9f`, `2abec75`, `cfafb72` | school, library O; solar U1 pe EC2 |
| 25 | Claude Code ca client MCP (după `claude-ai/mcp`) | `661d300` | school, library F5 |
| 26 | asistentul RAG + trusa ca întreg (după RAG) | `6a6fed6` | school, library F6 |
| 27 | logare și metrici (după lecțiile lor) | `89b06f7`, `a6dbb3d` | solar F7, F8 |
| 28 | F9–F17, U2–U4 (după lecția fiecăruia) | — | solar |

## Ce știi → ce e nou

| Pas | Tehnologie nouă | Unealtă AI nouă | Dificultate |
|---|---|---|---|
| Pregătirea | — | — | 1/5 |
| 1 | — (Flyway V1, JPA, Mockito, `Clock` injectat; Boot 4.1 din lecția `spring-flyway`) | skill scos dintr-un exemplu din model, folosit pe un proiect gol | 2/5 |
| 2 | — | subagent care doar citește, probat cu o greșeală pusă de tine | 2/5 |
| 3 | — | hook ales de tine, care chiar blochează | 2/5 |
| 4 | — | unealtă fără exemplu în model: o faci din `guard.py`, tipul îl alegi tu | 3/5 |
| 5 | `spring-flyway` ex. 4–8 (cu Bogdan) | — | 2/5 |
| 6 | — (F1 din planul tău, un singur `V1`) | recunoști singur ce merită o unealtă | 3/5 |
| 7–13 | — (F2–F5, U1 după `angular-api-calls` 8a–8e) | tipul îl alegi tu; apoi doar problema sau doar sarcina | 3/5 |
| 14–28 | lecția scrisă la începutul fiecărui pas | doar sarcina | 3–4/5 |

## Pe disc

```
mycode\
  projects\                  folderul de lucru = repo-ul agentic-toolkit; Claude pornește mereu de aici
    CLAUDE.md  .gitignore  .gitattributes  .claude\
    solar-sync-broker\       proiectul tău, pe planul lui
    agentic-online-shop\     modelul: de aici scoți uneltele; nu se modifică
    agentic-online-school\   de construit, cu CLAUDE.md-ul lui
    agentic-online-library\  de construit, cu CLAUDE.md-ul lui
  proiecte-vechi\            online-school\, online-shop\ (mutate la start)
  agentic-docs\              fișa asta, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei.

## Ce ai deja

- 10 skill-uri, 4 agenți, 2 hook-uri Python, CI de validare. La pregătire pleacă `explore-concepts` și `sync-concepts.yml` (trăiau din `docs/CONCEPTE.md`, care nu mai e în curs). Restul rămân cum sunt; o piesă e reluată doar la pasul unde apare nevoia ei. În fișa de acum: `new-spring-feature` → `spring-endpoint` (pasul 1), `spring-reviewer` → `reviewer` (pasul 2), `secret_scan.py` → `guard-secrets` (pasul 3) și `guard.py` → `guard-git` (pasul 4); conținutul nou vine din model, numele vechi pleacă cu `git mv`.
- Două piese pe aceeași sarcină nu rămân: una singură, cu `git mv`.
- Dacă un skill vechi îți strică un pas (se încarcă și spune altceva decât `CLAUDE.md`-ul proiectului), îi pui prin prompt `disable-model-invocation: true` în frontmatter și îl notezi în PR. Atât, până la pasul lui.

## Windows

- Git Bash pentru toate comenzile; `mvn`, nu `mvnw`; Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- Hook-urile rulează cu `python`: în Git Bash, `python --version` → `Python 3.…`. Dacă nu merge, instalezi Python 3 de pe python.org, cu „Add python.exe to PATH”, și oprești aliasurile Microsoft Store pentru `python.exe` și `python3.exe` (pașii la Pregătire, în `PASI.md`).
- MySQL-ul din `solar-sync-broker` și cel din `agentic-online-school` folosesc același port (3307): unul singur pornit.

Fișa se completează săptămânal, după lecțiile făcute.
