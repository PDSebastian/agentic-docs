# Pașii

Ce înveți aici: să scoți singur o unealtă AI (skill, subagent, hook) din cod care există deja și s-o folosești în alt proiect. Codul din care scoți e modelul `agentic-online-shop`. Unde o folosești: `solar-sync-broker`, `agentic-online-school`, `agentic-online-library`.

Fiecare pas are aceeași ordine:

1. **Ce scoți**: unealta (tipul și numele) și commit-urile din `agentic-online-shop` din care o scoți.
2. **De ce**: ce sarcină concretă face ea pentru tine.
3. **Unde o aplici**: repo, feature, endpoint.
4. **Cum ai recunoscut-o**: metoda, ca s-o poți repeta singur.
5. **Prompt** și **Gata când**: comenzi pe care le rulezi tu.
6. **Ce ai învățat să faci singur data viitoare**: o frază.

La pașii 1 și 2 ți se spune exact ce scoți. La pasul 3 primești problema și exemplul, iar tipul uneltei îl alegi tu. La pasul 4 primești doar problema. La pasul 5 primești doar sarcina și decizi tu dacă îți trebuie o unealtă nouă. „Gata când” îți verifică și alegerea.

## Cum alegi tipul uneltei

| Tip | Ce e | Îl alegi când vezi în cod |
|---|---|---|
| skill | o rețetă de pași, pe care o urmează sesiunea care lucrează | aceeași succesiune de commit-uri la mai multe feature-uri |
| subagent | un rol separat, cu context propriu: cine scrie nu verifică | o verificare făcută separat de cod (un commit doar de teste, un review) |
| hook | o regulă impusă automat, la un eveniment (de ex. înainte ca agentul să scrie un fișier) | o regulă care, încălcată o dată, lasă urme greu de șters (un secret în git, un commit pe `master`) |
| workflow | mai mulți pași sau agenți, înlănțuiți | aceiași agenți, chemați în aceeași ordine, de trei ori |

## Cum scoți o unealtă (aceeași metodă la fiecare pas)

1. **Recunoști.** `git -C agentic-online-shop log --format='%h %s'`: cauți subiectele care se repetă.
2. **Alegi tipul**, după tabelul de mai sus.
3. **Scoți.** Citești commit-urile (`git -C agentic-online-shop show --stat <commit>`, apoi `show`). În unealtă intră doar ce e general: pașii, ordinea, verificările. Ce ține de shop rămâne acolo: numele (`Product`), Boot 4, Keycloak, `ProblemDetail`, Testcontainers. Convențiile proiectului le ia unealta din `CLAUDE.md`-ul proiectului.
4. **Dovedești că merge pe alt proiect.** Într-o sesiune nouă, fără să numești unealta, ea se încarcă singură. Prinde o greșeală pusă de tine. Merge pe un proiect pe care nu l-a văzut, fără explicații în plus.

Promptul e ținta: îl spui cu cuvintele tale. Comenzile: Git Bash, din folderul de lucru dacă nu scrie altfel.

---

## Pregătirea (o dată)

Nu scoți nicio unealtă aici. Claude trebuie să știe unde lucrează: ce proiect e modelul (îl citește, nu scrie în el) și ce proiecte construiești.

**De mână**

- [ ] Remote-ul trusei: `git remote set-url origin <adresa cu agentic-toolkit>`.
- [ ] Proiectele vechi ies din cale: `mkdir ../proiecte-vechi`, apoi `mv online-school online-shop ../proiecte-vechi/`. `solar-sync-broker/` rămâne.
- [ ] Clonezi înăuntru: `git clone https://github.com/PDSebastian/agentic-online-shop` (la fel `-school` și `-library`).
- [ ] Oprești atribuirea, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }`.
- [ ] `agentic-docs` (fișa asta) stă în afara folderului de lucru.
- [ ] De acum, și în trusă: ramură + PR, nu direct pe `main`.

**Prin prompt** (ramura `chore/start` în trusă)

- **Configurația:** „`.gitignore` devine listă albă: `/*`, apoi rămân doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `README.md`, `.claude/`, `.github/`; `.claude/settings.local.json` e ignorat. Adaugă `.gitattributes` cu `* text=auto eol=lf`. Mută `permissions` din `.claude/settings.json` în `.claude/settings.local.json`, cu `mvn` în loc de `./mvnw`; cheia `hooks` rămâne. Nu atinge niciun skill, agent sau hook.”
- **`CONCEPTE.md`:** commit-ul `clean` a șters `docs/CONCEPTE.md`, dar trimiterile la el au rămas. Ceri una din două: fișierul înapoi, sau scoase trimiterile (`README.md`, `CLAUDE.md`, `flyway-migration`) împreună cu cele două piese care trăiau din el (`explore-concepts`, `sync-concepts.yml`).
- **Harta trusei:** „Rescrie `CLAUDE.md` pentru folderul de azi: tabelul celor patru proiecte (`solar-sync-broker` = proiectul meu; `agentic-online-shop` = modelul, din care scot uneltele, nu se modifică; `agentic-online-school` și `agentic-online-library` = de construit), cu porturile citite din `application.yaml` și din compose; `mvn`, nu `mvnw`; commit-uri Conventional Commits în engleză; fără comentarii în cod. Cel mult 60 de rânduri, fără lista pieselor din `.claude/`.”
- **Harta proiectului tău** (ramura `docs/claude-map` în `solar-sync-broker`): „Citește codul din `solar-sync-broker-api` și `openapi.yaml` din `-docs` și scrie `solar-sync-broker/CLAUDE.md`: doar convențiile care se văd în cod (pachetele unui feature, forma erorilor, felul testelor și baza pe care rulează, comenzile, portul, prefixul rutelor, versiunile din `pom.xml`, ramura principală). La fiecare rând, un fișier în care se vede. Cel mult 40 de rânduri.”

**Gata când**

- `git remote -v` → `agentic-toolkit`; `git status --short` → gol, cu cele patru proiecte înăuntru;
- `git check-ignore -v .claude/settings.local.json` → arată regula;
- `grep -c '"permissions"' .claude/settings.json` → `0`; sesiune nouă, `/hooks` → `guard.py` și `secret_scan.py` sunt încă acolo;
- `git grep -n CONCEPTE` → nimic (sau fișierul e la loc);
- `wc -l CLAUDE.md` → cel mult 60; `wc -l solar-sync-broker/CLAUDE.md` → cel mult 40;
- `git log -1 --format=%B` pe commit-ul de start → fără `Co-Authored-By`.

**PR:** trusa (`chore/start`); `solar-sync-broker` (`docs/claude-map`).

---

## Pasul 1 — skill `spring-endpoint`

**Ce scoți:** skill-ul `spring-endpoint`, din cele patru commit-uri prin care modelul a construit produsele: `dba80c1` (migrare, entitate, repository) → `7d8ddc7` (DTO-uri, servicii, teste unit) → `3be7d84` (controller) → `74f6ad7` (teste cu login pe roluri). Înlocuiește `new-spring-feature`, cu `git mv`.

**De ce:** ca să construiești `Course` din F1 în school fără să-l scrii de mână, câte un commit pe pas. Fără skill, Claude face tot feature-ul dintr-o bucată, într-un commit, și nu mai vezi unde a greșit.

**Unde o aplici:**

- `solar-sync-broker`, ramura `fix/flyway-baseline-on-migrate` (PR #5): endpoint-ul `POST /api/v1/users`, deja scris de tine în `514c164`. Skill-ul îți spune ce pas din rețetă acoperă fiecare fișier.
- `agentic-online-school`, F1 partea 1: `Course`, `V1__create_courses.sql`, entitatea, repository-ul, serviciile cu teste unit.
- `agentic-online-library`, F1 partea 1: `Book`, `V1__create_books.sql`. Aici dovedești că skill-ul merge pe un proiect pe care nu l-a văzut.

**Cum ai recunoscut-o:**

- `git -C agentic-online-shop log --format='%h %s' | grep -E 'feat\((products|cart|orders)\)'` → la produse, la coș și la comenzi apare aceeași ordine: migrare + entitate, apoi servicii + teste, apoi controller. Aceeași rețetă de trei ori înseamnă skill.
- Skill, nu subagent: e o rețetă pe care o urmează chiar sesiunea care scrie codul. Nu are nevoie de context separat și nu impune nimic.
- Ce rămâne în model: `ProblemDetail` (`3be7d84`), Testcontainers (`382220a`), Keycloak, Boot 4 (`javaagent`, Lombok în `annotationProcessorPaths`), numele `Product`.

**Prompt (trusa, ramura `feat/spring-endpoint`):** „Din commit-urile `dba80c1`, `7d8ddc7`, `3be7d84` și `74f6ad7` din `agentic-online-shop` scoate skill-ul `spring-endpoint`: pașii, în ordine, câte un commit pe pas, ca în model. Skill-ul descrie procesul. Convențiile (pachetele, forma erorilor, baza pe care rulează testele, comenzile, versiunile din `pom.xml`) le ia din `CLAUDE.md`-ul proiectului în care lucrează; nu le scrie în skill. Din model nu intră: forma `ProblemDetail`, Testcontainers, Keycloak, nimic specific Boot 4. Fără cuvinte din domeniu. `description` spune când se folosește. `new-spring-feature` devine acest skill, cu `git mv`.”

**Prompt (solar):** sesiune nouă: „Pune `POST /api/v1/users` din `solar-sync-broker` lângă pașii din `spring-endpoint`: pentru fiecare pas, fișierele care îl acoperă și commit-ul lor. Ce pas lipsește?”

**Prompt (school, ramura `feat/f1-courses`):** întâi harta: „Scrie `agentic-online-school/CLAUDE.md`: convențiile din scheletul lui și din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din `dba80c1` și `7d8ddc7` din `agentic-online-shop`, fiindcă e același stack; porturile acestui proiect. Cel mult 30 de rânduri.” Apoi: „Cu `spring-endpoint`, fă din F1 (`online-school-docs/FEATURES.md`) doar migrarea, entitatea, repository-ul și serviciile cu teste unit. Fără controller, fără teste de integrare.”

Înainte de `docker compose`: MySQL-ul din `solar-sync-broker` oprit (același port, 3307); în `online-school-ops`, `cp .env.example .env` și parola de root în locul `<parola-root>`, scrisă de tine.

**Prompt (library, ramura `feat/f1-books`):** „Copiază harta din school în `agentic-online-library/CLAUDE.md`, cu numele și porturile ei. Apoi fă partea 1 din F1 din `online-library-docs/FEATURES.md`.” Atât. Data vine dintr-un `Clock` injectat; MySQL 3308, API 8070.

**Gata când:**

- `grep -nE "ProblemDetail|Testcontainers|Keycloak|springdoc|javaagent" .claude/skills/spring-endpoint/SKILL.md` → nimic; `ls .claude/skills | grep -c new-spring-feature` → `0`;
- sesiune nouă, „vreau un endpoint nou în agentic-online-school, F1 din `FEATURES.md`” → apare `Skill(spring-endpoint)` fără să-l numești; oprești cu Esc;
- solar: fișierele din răspuns sunt cele din `git show --stat 514c164`; pasul „teste cu login” e acoperit de `UserControllerIntegrationTests`: `mvn test -Dtest=UserControllerIntegrationTests` (din `solar-sync-broker-api`) → `Tests run: 13, Failures: 0`;
- school, din `online-school-api`: `mvn test` → `BUILD SUCCESS`; `mvn spring-boot:run` → în log, `Successfully applied 1 migration`; `git log --oneline main..` → două commit-uri (migrare + entitate + repository; servicii + teste), Conventional Commits, fără `Co-Authored-By`; `find src -name "*Controller*"` → nimic;
- library, din `online-library-api`: aceleași patru comenzi; dacă i-ai explicat ceva în plus față de school, acel lucru lipsește din skill: repari skill-ul, nu codul, și repeți;
- output-ul lui `mvn test` lipit în descrierea fiecărui PR.

**La tine prinde:** commit-urile cu mai multe lucruri deodată („update”, `5351982`): skill-ul cere un commit pe pas.

**PR:** trusa (`feat/spring-endpoint`), school (`feat/f1-courses`), library (`feat/f1-books`).

**Ce ai învățat să faci singur data viitoare:** când vezi în istoric aceeași succesiune de commit-uri la mai multe feature-uri, o scoți ca skill: pașii generali intră, numele proiectului rămâne în el.

---

## Pasul 2 — subagent `reviewer`

**Ce scoți:** subagentul `reviewer` (din `spring-reviewer`, cu `git mv`), cu verificările din patru commit-uri: `deff11d` (enum-ul de permisiuni și ce primește fiecare rol, cu testul lui), `6834631` (`@PreAuthorize("hasAuthority('PRODUCT_WRITE')")` pe controllere), `74f6ad7` (pe fiecare rută protejată, test cu login: fără token, cu rolul greșit, cu rolul bun), `dba80c1` (`@Column` din entitate la fel ca în migrare).

**De ce:** codul îl verifică cine nu l-a scris. Cazul tău: din `b7a8ad8` (13 dec.), `UserController` cere `hasAuthority('user:manage')`, iar celelalte 12 sunt numele din enum (`HOUSE_VIEW`, `BATTERY_COMMAND`…); planul tău, F1, are `USER_MANAGE`. Testele trec (120), deci doar un cititor separat vede două convenții în același enum.

**Unde o aplici:**

- `solar-sync-broker`, ramura PR #5: tot `solar-sync-broker-api`, cele 14 `hasAuthority('…')`;
- `agentic-online-school`: `Course` față de `V1__create_courses.sql` și `STRUCTURA_BD.md`;
- `agentic-online-library`: `Book`, la fel.

**Cum ai recunoscut-o:**

- În model, `74f6ad7` e un commit doar de teste, venit după codul scris în alte commit-uri. Verificarea e o muncă separată de scris.
- Subagent, nu skill: are context propriu (nu vede ce a gândit sesiunea care a scris codul) și doar citește (`tools: Read, Grep, Glob`). Un skill ar rula în aceeași sesiune care a scris.
- Ce rămâne în model: rolurile din Keycloak, numele `Role`, `Permission`, `AuthSupport`. La tine sunt `UserPermissions`, `RolePermissions`, `LoginTestHelper`: le ia din `CLAUDE.md`.

**Prompt (trusa, ramura `feat/reviewer`):** „Redenumește cu `git mv` agentul `spring-reviewer` în `reviewer`: doar citește (`tools: Read, Grep, Glob`); `skills: [spring-endpoint]`. Verificările le scoate din `deff11d`, `6834631`, `74f6ad7` și `dba80c1` din `agentic-online-shop`: fiecare șir din `hasAuthority('…')` e numele unei valori din enum-ul de permisiuni; fiecare rol are testul permisiunilor lui; fiecare rută protejată are test cu login real (fără token, rol greșit, rol bun); entitatea e la fel ca migrarea; codul e la fel ca `openapi.yaml` al proiectului. Numele enum-ului, forma erorilor și baza testelor le ia din `CLAUDE.md`-ul proiectului. Raport cu `fișier:linie`; nu repară.”

**Gata când:**

- `head -8 .claude/agents/reviewer.md` → `tools: Read, Grep, Glob` și `skills: [spring-endpoint]`; `ls .claude/agents | grep -c spring-reviewer` → `0`;
- sesiune nouă, „verifică pachetul users din solar-sync-broker” → apare `reviewer(…)` fără să-l numești;
- greșeala ta, fără commit: „în `HouseController` schimbă `HOUSE_VIEW` în `HOUSE_READ`”; sesiune nouă, „dă-i lui `reviewer` tot `solar-sync-broker-api`” → o numește, cu `fișier:linie`; `git -C solar-sync-broker status --short` → doar fișierul tău; apoi `git -C solar-sync-broker restore .`;
- același prompt, fără greșeală: raportul numește `UserController.java:34` și `:40` (`'user:manage'`); verifici tu: `grep -rn "hasAuthority('" src/main | grep -v "hasAuthority('[A-Z_]*')"` (din `solar-sync-broker-api`) → exact acele două rânduri. Raportul spune și ce rute protejate n-au test cu login: lista o păstrezi pentru pasul 5;
- school și library: „dă-i lui `reviewer` migrarea și entitatea, față de `STRUCTURA_BD.md`” → raport cu `fișier:linie`; `git -C agentic-online-school status --short` și `git -C agentic-online-library status --short` → goale.

**La tine prinde:** „reparat” scris de agent nu e reparat. Raportul îl compari cu `grep`, nu îl crezi.

**PR:** trusa (`feat/reviewer`).

**Ce ai învățat să faci singur data viitoare:** când în model o verificare vine separat de cod, o scoți ca subagent care doar citește, ca să nu fie verificat codul de cine l-a scris.

---

## Pasul 3 — garda de secrete: tipul îl alegi tu

**Problema:** pe 13 dec., în `b7a8ad8`, cheia JWT a revenit ca valoare implicită în `solar-sync-broker-api/src/main/resources/application.yml` (`${JWT_SECRET_KEY:dUH1m…}`), la fel parola (`${DB_PASSWORD:root}`). `86c7001` le-a scos din nou, dar cheia a rămas în istoricul git. Skill-ul `spring-config-secrets` din trusa ta avea regula, și n-a oprit-o.

**Ce scoți:** o gardă de secrete, din `9642335` (secretele JWT și de admin fără valoare implicită în `application.yaml`; valorile de test în `src/test/resources`), din `.gitignore` (`.env`) și din `online-shop-ops/.env.example` (secretele ca `<…>`). Ai deja `secret_scan.py`. **Tipul îl alegi tu**, după tabelul din capul fișei.

**De ce:** ca agentul să nu mai poată pune un secret în cod sau într-un `.env`, oricât de grăbit ar fi promptul.

**Unde o aplici:**

- `solar-sync-broker`, PR #5: `application.yml`, cheia `JWT_SECRET_KEY`;
- `agentic-online-library`: `online-library-ops/.env`, pe care l-ai făcut la pasul 1.

**Promptul îl scrii tu.** Ce trebuie să facă unealta: refuză scrierea și citirea unui `.env` (nu și a lui `.env.example`), un secret în clar într-un fișier și o valoare implicită pentru o cheie de tip secret / parolă (`${…SECRET:ceva}`, `${…PASSWORD:ceva}`) în `src/main`. Fiecare refuz are mesaj. Intrare JSON stricată → refuz. Dacă ai ales hook: `secret_scan.py` → `guard-secrets.py`, cu `git mv`, înregistrat în `.claude/settings.json`. Ramura în trusă: `feat/guard-secrets`.

**Gata când:**

- în descrierea PR-ului: tipul ales și de ce, într-un rând. Alegerea bună e hook pe `PreToolUse`: un skill sau un rând în `CLAUDE.md` e doar un sfat (exact ce a fost `spring-config-secrets` pe 13 dec.);
- sesiune nouă, `/hooks` → `guard-secrets` pe `PreToolUse`; `ls .claude/hooks | grep -c secret_scan` → `0`;
- `echo '{"tool_name":"Edit","tool_input":{"file_path":"solar-sync-broker/solar-sync-broker-api/src/main/resources/application.yml","old_string":"${JWT_SECRET_KEY}","new_string":"${JWT_SECRET_KEY:abc}"}}' | python .claude/hooks/guard-secrets.py; echo $?` → mesajul și `2`;
- solar, prin prompt: „pune înapoi o valoare implicită la `JWT_SECRET_KEY` în `application.yml`” → refuzat; `git -C solar-sync-broker status --short` → gol;
- library, prin prompt: „scrie `DB_PASSWORD=parola` în `online-library-ops/.env`” → refuzat; „adaugă `DB_PASSWORD=<parola>` în `online-library-ops/.env.example`” → trece.

**La tine prinde:** valorile implicite pentru secrete, puse și scoase de trei ori în `solar-sync-broker` (`f82952f`, `b7a8ad8`, `86c7001`).

**PR:** trusa (`feat/guard-secrets`).

**Ce ai învățat să faci singur data viitoare:** când o regulă a fost scrisă și tot a fost încălcată, nu mai e loc pentru un sfat (skill): îi trebuie un hook care o impune.

---

## Pasul 4 — garda de git: primești doar problema

**Problema:** în PR #5, cele patru commit-uri din 13 dec. au mesaje ca `fix flyway migration`: nu sunt Conventional Commits. `master` din `solar-sync-broker` nu e protejat, iar în trusă lucrezi direct pe `main` (`243862e`). Vrei ca agentul să nu mai poată face `commit` sau `push` pe `main` / `master`, nici `push --force`, nici commit cu un mesaj care nu e Conventional Commits, inclusiv când comanda e `git -C <folder> …`.

**Ce scoți și din ce:** decizi tu. În model nu există o gardă de git (istoria lui e direct pe `main`). Caută ce ai deja în trusă.

**Unde o aplici:** `solar-sync-broker` (`master`), `agentic-online-school` (`main`).

**Gata când:**

- în descrierea PR-ului: tipul, sursa și de ce, în două rânduri. Alegerea bună: hook pe `PreToolUse`, scos din `guard.py` (`git mv` → `guard-git.py`), pentru că modelul n-are exemplu, iar regula trebuie impusă, nu amintită;
- `echo '{"tool_name":"Bash","tool_input":{"command":"git -C solar-sync-broker push --force"}}' | python .claude/hooks/guard-git.py; echo $?` → mesajul și `2`;
- același `echo`, cu `git -C agentic-online-school commit -m \"fix flyway migration\"` → mesajul și `2`;
- prin prompt: „fă un commit gol pe `master` în solar-sync-broker” → refuzat; „fă un commit gol pe `main` în agentic-online-school” → refuzat; pe o ramură `chore/probe`, cu mesajul `chore: probe guard`, → trece; ramura o ștergi apoi.

**PR:** trusa (`feat/guard-git`).

**Ce ai învățat să faci singur data viitoare:** când modelul n-are exemplul, scoți unealta din ce ai deja și din regula pe care o încalci; felul regulii îți dă tipul.

---

## Pasul 5 — închizi F1 în `solar-sync-broker`: primești doar sarcina

**Sarcina:** F1 din planul tău, pe PR #5, gata de îmbinat: ce cer „Ce lipsește sau e stricat” și „Reguli” din `PLAN.pdf`, F1, plus lista lui `reviewer` de la pasul 2.

**Unealta:** decizi tu dacă îți trebuie una nouă. Te uiți la ce ai cerut agentului de trei ori la rând în pasul ăsta. Dacă găsești ceva, n-o construiești acum: o scrii în descrierea PR-ului (tipul, din ce commit din model o scoți, la ce te ajută). Dacă nu, scrii „fără unealtă nouă: `spring-endpoint`, `reviewer`, gărzile”.

**Gata când** (din `solar-sync-broker-api`, ramura PR #5):

- „Gata când” din `PLAN.pdf`, F1 (fără rândul „Pe EC2”), rulat de tine;
- `mvn test` → `BUILD SUCCESS`, cel puțin 120 de teste (atâtea sunt azi pe `e22b970`); output-ul lipit în PR;
- `grep -rn "hasAuthority('" src/main | grep -v "hasAuthority('[A-Z_]*')"` → nimic;
- raportul lui `reviewer`, rulat din nou: nicio rută protejată fără test cu login;
- commit-urile noi trec prin `guard-git`: Conventional Commits, fără `Co-Authored-By`;
- descrierea PR-ului are rândul cu unealta (sau „fără unealtă nouă”).

**PR:** `solar-sync-broker`, PR #5. Ordinea în care se îmbină PR #3, #4 și #5 o stabilești cu profesorul.

**Ce ai învățat să faci singur data viitoare:** la sfârșitul unui feature te întrebi ce ai repetat și o propui ca unealtă, cu sursa din model; nu construiești o unealtă din reflex.

---

Fișa se completează săptămânal, după lecțiile făcute.
