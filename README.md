# Curs agentic — ce ai de făcut

Scopul: înveți să scoți unelte AI (skill-uri, subagenți, hook-uri) dintr-un proiect care le are deja și să le folosești în proiectele tale. Le scoți din `agentic-online-shop` și le folosești în `agentic-online-school` și `agentic-online-library`. Nu scrii cod de mână; agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Fiecare pas spune ce scoatem și de ce.** „Acum scoatem X din `agentic-online-shop`, pentru că vrem să-l folosim la Y în school și library.” Y e ce ar merge prost fără unealtă.
2. **Unealta o scoți din model.** `agentic-online-shop` are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești (`git -C agentic-online-shop show --stat <commit>`). Din exemplul potrivit ceri lui Claude unealta.
3. **O folosești în `agentic-online-school`, apoi în `agentic-online-library`.** O unealtă e gata doar după ce a mers în amândouă. Ce ai explicat în plus în library față de school lipsește din unealtă: o repari pe ea.
4. **Unealta descrie procesul; convențiile vin din proiect.** Pachetele, forma erorilor, baza testelor și versiunile stau în `CLAUDE.md`-ul fiecărui proiect, nu în unealtă.
5. **Agentul lucrează doar pe ce știi tu.** În fișă sunt doar pașii pe care îi poți face acum. Ce din model cere ceva ce n-ai învățat încă (Keycloak, `ProblemDetail`, Testcontainers) nu intră în unealtă. Agentul nu aduce niciodată el o tehnologie nouă.
6. **Modelul nu se modifică.** Îl citești, nu scrii în el.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat. Exemplu al tău: descrierea PR #3 din `solar-sync-broker` spune „adaug `maven-failsafe-plugin`, CI rulează `mvn verify`”, iar ultimul commit al PR-ului (`9494b76`) scoate failsafe și rulează `mvn test`.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa (`agentic-docs`) nu se dă agentului: conține greșelile de pus la probă. Stă în afara folderului de lucru; promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce scoatem | De ce | Unde o folosești |
|---|---|---|---|
| Start | harta `CLAUDE.md` | Claude trebuie să știe ce e modelul (doar citit) și ce construiești | trusa |
| 1 | skill `spring-endpoint` | F1 pas cu pas, câte un commit pe pas, nu dintr-o bucată | school (`Course`), library (`Book`): F1, partea 1 |
| 2 | subagent `reviewer` | codul îl verifică cine nu l-a scris: entitatea față de migrare și de `STRUCTURA_BD.md` | school, library: F1, partea 1 |
| 3 | hook-uri `guard-secrets`, `guard-git` | fără parole în `.env` scrise de agent, fără commit direct pe `main` | school, library |

## Ce știi → ce e nou

| Pas | Tehnologie nouă | Unealtă AI nouă | Dificultate |
|---|---|---|---|
| Start | — | — | 1/5 |
| 1 | — (Flyway V1, JPA, Mockito, `Clock` injectat; Boot 4.1 din lecția `spring-flyway`) | skill scos dintr-un exemplu din model, folosit pe un proiect gol | 2/5 |
| 2 | — | subagent care doar citește, probat cu o greșeală pusă de tine | 2/5 |
| 3 | — | hook care chiar blochează (ale tale ratează `git -C` sau doar avertizează) | 2/5 |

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

- 10 skill-uri, 4 agenți, 2 hook-uri Python, CI de validare. Rămân cum sunt; o piesă e reluată doar la pasul unde apare nevoia ei. În fișa de acum: `new-spring-feature` → `spring-endpoint` (pasul 1), `spring-reviewer` → `reviewer` (pasul 2), `secret_scan.py` → `guard-secrets` și `guard.py` → `guard-git` (pasul 3); conținutul nou vine din model, numele vechi pleacă cu `git mv`.
- Două piese pe aceeași sarcină nu rămân: una singură, cu `git mv`.
- Dacă un skill vechi îți strică un pas (se încarcă și spune altceva decât `CLAUDE.md`-ul proiectului), îi pui prin prompt `disable-model-invocation: true` în frontmatter și îl notezi în PR. Atât, până la pasul lui.

## Windows

- Git Bash pentru toate comenzile; `mvn`, nu `mvnw`; Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- MySQL-ul din `solar-sync-broker` și cel din `agentic-online-school` folosesc același port (3307): unul singur pornit.

Fișa se completează săptămânal, după lecțiile făcute.
