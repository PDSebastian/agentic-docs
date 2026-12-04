# Curs agentic — ce ai de făcut

Scopul: înveți să lucrezi agentic. Nu scrii cod de mână; agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Începi în proiectul tău**, `solar-sync-broker`, unde știi tot: endpoint-urile din planul tău, prin prompt. Ce ai repetat devine unealtă AI.
2. **Aceeași unealtă o folosești în celelalte aplicații:** `agentic-online-school`, apoi `agentic-online-library`. `agentic-online-shop` e modelul, doar de citit. Ce e general intră în unealtă; convențiile rămân în `CLAUDE.md`-ul fiecărui proiect. O unealtă nefolosită în celelalte aplicații nu e gata; dacă într-una nu se poate încă, pasul spune de ce.
3. **Agentul lucrează doar pe ce știi tu.** În fișă sunt doar pașii pe care îi poți face acum, cu ce ai dovedit în git. Agentul nu aduce niciodată el o tehnologie nouă.
4. **Uneltele cresc mai repede decât tehnologia**, cât timp codul de sub ele e din ce știi. Ținta: sesiunea ta principală dă un feature unei unelte și verifică.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat. Exemplu al tău: descrierea PR #3 spune „adaug `maven-failsafe-plugin`, CI rulează `mvn verify`”, iar ultimul commit al PR-ului (`9494b76`) scoate failsafe și rulează `mvn test`.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa (`agentic-docs`) nu se dă agentului: conține greșelile plantate. Stă în afara folderului de lucru; promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce faci | Unealta care iese | Scoasă din | Folosită în |
|---|---|---|---|---|
| start | folderul de lucru, hărțile | harta `CLAUDE.md` | — | fiecare proiect are harta lui |
| A | verifici ce ai făcut deja din planul tău F1 (`/auth/me`, `POST /users`, `GET /users`) | skill `spring-endpoint` → subagent `reviewer` | commit-urile tale `b0e3b30`, `514c164`, `e09c2a3` | school, library · D.1 |
| B | F1 în school și library, partea 1 | — (uneltele din A, completate) | — | — |
| D | închizi F1 din plan; gărzile | hook-uri `guard-git`, `guard-secrets` | regulile încălcate până aici; `guard.py`, `secret_scan.py` | school, library |

## Ce știi → ce e nou

| Pas | Tehnologie nouă | Unealtă AI nouă | Dificultate |
|---|---|---|---|
| start | — | — | 1/5 |
| A | — (CRUD command/query, JWT + `@PreAuthorize`, Mockito, MockMvc pe H2 cu login real, ca în `b0e3b30`) | skill scos din ce ai repetat, probat cu o greșeală plantată; subagent care doar citește | 2/5 |
| B | — (Flyway V1, JPA, Mockito, `Clock` injectat; Boot 4.1 din lecția `spring-flyway`) | — (aceleași unelte pe alt proiect: le completezi) | 2/5 |
| D | — | hook care chiar blochează (ale tale ratează `git -C` sau doar avertizează) | 2/5 |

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

- 10 skill-uri, 4 agenți, 2 hook-uri Python, CI de validare. Rămân cum sunt; o piesă e reluată doar la pasul unde apare nevoia ei. În fișa de acum: `new-spring-feature` → `spring-endpoint` (A.3), `spring-reviewer` → `reviewer` (A.4), `guard.py` → `guard-git` și `secret_scan.py` → `guard-secrets` (D.2).
- Două piese pe aceeași sarcină nu rămân: una singură, cu `git mv`.
- Dacă un skill vechi îți strică un pas (se încarcă și spune altceva decât `CLAUDE.md`-ul proiectului), îi pui prin prompt `disable-model-invocation: true` în frontmatter și îl notezi în PR. Atât, până la pasul lui.

## Windows

- Git Bash pentru toate comenzile; `mvn`, nu `mvnw`; Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- MySQL-ul din `solar-sync-broker` și cel din `agentic-online-school` folosesc același port (3307): unul singur pornit.

Fișa se completează săptămânal, după lecțiile făcute.
