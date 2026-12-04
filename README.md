# Curs agentic — ce ai de făcut

Scopul: înveți să lucrezi agentic. Nu scrii cod de mână; agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Uneltele le scoți din model.** `agentic-online-shop` e aplicația care are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești. Din exemplul potrivit ceri lui Claude unealta (skill, subagent, hook).
2. **Unealta o aplici întâi în proiectul tău**, `solar-sync-broker`, pe ce ai scris deja: arată ce lipsește sau ce e altfel. Apoi în `agentic-online-school` și `agentic-online-library`. O unealtă neaplicată în celelalte proiecte nu e gata; dacă într-unul nu se poate încă, pasul spune de ce.
3. **Unealta descrie procesul; convențiile vin din proiect.** Modelul e pe alt stack decât tine (Boot 4.1, Keycloak, `ProblemDetail`; tu: Boot 3.5, JWT propriu, `ApiErrorResponse`). Ce e general intră în unealtă; pachetele, forma erorilor, baza testelor și versiunile rămân în `CLAUDE.md`-ul fiecărui proiect.
4. **Agentul lucrează doar pe ce știi tu.** În fișă sunt doar pașii pe care îi poți face acum, cu ce ai dovedit în git. Ce din model cere ceva ce n-ai învățat încă nu intră în unealtă. Agentul nu aduce niciodată el o tehnologie nouă.
5. **Modelul nu se modifică.** Îl citești (`git -C agentic-online-shop show --stat <commit>`), nu scrii în el.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat. Exemplu al tău: descrierea PR #3 spune „adaug `maven-failsafe-plugin`, CI rulează `mvn verify`”, iar ultimul commit al PR-ului (`9494b76`) scoate failsafe și rulează `mvn test`.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa (`agentic-docs`) nu se dă agentului: conține greșelile plantate. Stă în afara folderului de lucru; promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce faci | Unealta care iese | Extrasă din (model) | Aplicată în |
|---|---|---|---|---|
| start | folderul de lucru, hărțile | harta `CLAUDE.md` | — | fiecare proiect are harta lui |
| A | verifici ce ai făcut deja din F1 (`/auth/me`, `POST /users`, `GET /users`, permisiunile casei) | skill `spring-endpoint` → subagent `reviewer` | `dba80c1`, `7d8ddc7`, `3be7d84`, `74f6ad7` · `deff11d`, `6834631` | solar (commit-urile tale) · school, library · D.1 |
| B | F1 în school și library, partea 1 | — (uneltele din A, completate) | — | — |
| D | închizi F1 din plan; gărzile | hook-uri `guard-secrets`, `guard-git` | `9642335`, `.gitignore`, `.env.example` · `guard-git`: fără exemplu în model (din `guard.py`) | solar, school, library |

## Ce știi → ce e nou

| Pas | Tehnologie nouă | Unealtă AI nouă | Dificultate |
|---|---|---|---|
| start | — | — | 1/5 |
| A | — (CRUD command/query, JWT + `@PreAuthorize`, Mockito, MockMvc pe H2 cu login real, ca în `b0e3b30`) | skill scos dintr-un exemplu din model, probat pe codul tău și cu o greșeală plantată; subagent care doar citește | 2/5 |
| B | — (Flyway V1, JPA, Mockito, `Clock` injectat; Boot 4.1 din lecția `spring-flyway`) | — (aceleași unelte pe alt proiect: le completezi) | 2/5 |
| D | — | hook care chiar blochează (ale tale ratează `git -C` sau doar avertizează) | 2/5 |

## Pe disc

```
mycode\
  projects\                  folderul de lucru = repo-ul agentic-toolkit; Claude pornește mereu de aici
    CLAUDE.md  .gitignore  .gitattributes  .claude\
    solar-sync-broker\       proiectul tău, cu CLAUDE.md-ul lui
    agentic-online-shop\     modelul: de aici scoți uneltele; nu se modifică
    agentic-online-school\   de construit, cu CLAUDE.md-ul lui
    agentic-online-library\  de construit, cu CLAUDE.md-ul lui
  proiecte-vechi\            online-school\, online-shop\ (mutate la start)
  agentic-docs\              fișa asta, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei.

## Ce ai deja

- 10 skill-uri, 4 agenți, 2 hook-uri Python, CI de validare. Rămân cum sunt; o piesă e reluată doar la pasul unde apare nevoia ei. În fișa de acum: `new-spring-feature` → `spring-endpoint` (A.3), `spring-reviewer` → `reviewer` (A.4), `secret_scan.py` → `guard-secrets` și `guard.py` → `guard-git` (D.2); conținutul nou vine din model, numele vechi pleacă cu `git mv`.
- Două piese pe aceeași sarcină nu rămân: una singură, cu `git mv`.
- Dacă un skill vechi îți strică un pas (se încarcă și spune altceva decât `CLAUDE.md`-ul proiectului), îi pui prin prompt `disable-model-invocation: true` în frontmatter și îl notezi în PR. Atât, până la pasul lui.

## Windows

- Git Bash pentru toate comenzile; `mvn`, nu `mvnw`; Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- MySQL-ul din `solar-sync-broker` și cel din `agentic-online-school` folosesc același port (3307): unul singur pornit.

Fișa se completează săptămânal, după lecțiile făcute.
