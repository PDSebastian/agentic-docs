# Pașii

Ce înveți aici: să scoți singur o unealtă AI (skill, subagent, hook) din cod care există deja și s-o folosești în alt proiect. Codul din care scoți e modelul `agentic-online-shop`. Unde o folosești: `solar-sync-broker`, `agentic-online-school`, `agentic-online-library`.

Fiecare pas are aceeași ordine:

1. **Ce scoți**: unealta (tipul și numele) și commit-urile din `agentic-online-shop` din care o scoți.
2. **De ce**: ce sarcină concretă face ea pentru tine.
3. **Unde o aplici**: repo, feature, endpoint.
4. **Cum ai recunoscut-o**: metoda, ca s-o poți repeta singur.
5. **Prompt** și **Gata când**: comenzi pe care le rulezi tu.
6. **Ce ai învățat să faci singur data viitoare**: o frază.

La pașii 1 și 2 ți se spune exact ce scoți. La pașii 3, 7, 8, 11, 12 primești problema și exemplul, iar tipul uneltei îl alegi tu. La 4 primești problema și sursa (`guard.py`-ul tău), la 9 și 15 doar problema. De la pasul 6 încolo, tot mai des primești doar sarcina și decizi tu dacă îți trebuie o unealtă nouă. „Gata când” îți verifică și alegerea.

Unde un pas începe cu „Înainte: lecția …”, nu-l începi până n-ai făcut lecția cu Bogdan.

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

Aici nu scoți nimic din `agentic-online-shop`: scrii harta, adică `CLAUDE.md`, pentru trusă și pentru `solar-sync-broker`. O scrii pentru că, fără ea, Claude nu știe că `agentic-online-shop` e modelul (îl citește, nu scrie în el) și ce proiecte construiești, așa că poate scrie în model. Harta nu vine din shop: o scrii pentru folderul tău.

**De mână**

- [ ] Numele trusei: pe GitHub, repo-ul e deja redenumit din `mycode-toolkit` în `agentic-toolkit` (adresa veche doar redirecționează). Dacă în Settings → General → Repository name apare încă `mycode-toolkit`, îl schimbi acolo în `agentic-toolkit`. Apoi, în folderul de lucru: `git remote set-url origin https://github.com/PDSebastian/agentic-toolkit.git`.
- [ ] Python pentru hook-uri: în Git Bash, `python --version` → `Python 3.…`. Dacă nu găsește comanda sau deschide Microsoft Store: instalezi Python 3 de pe python.org, cu „Add python.exe to PATH” bifat, oprești aliasurile `python.exe` și `python3.exe` (Settings → Apps → Advanced app settings → App execution aliases) și redeschizi Git Bash.
- [ ] Proiectele vechi ies din cale: `mkdir ../proiecte-vechi`, apoi `mv online-school online-shop ../proiecte-vechi/`. `solar-sync-broker/` rămâne.
- [ ] Clonezi înăuntru: `git clone https://github.com/PDSebastian/agentic-online-shop` (la fel `-school` și `-library`).
- [ ] Oprești atribuirea, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }`.
- [ ] `agentic-docs` (fișa asta) stă în afara folderului de lucru.
- [ ] De acum, și în trusă: ramură + PR, nu direct pe `main`.

**Prin prompt** (ramura `chore/start` în trusă)

- **Configurația:** „`.gitignore` devine listă albă: `/*`, apoi rămân doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `README.md`, `.claude/`, `.github/`; `.claude/settings.local.json` e ignorat. Adaugă `.gitattributes` cu `* text=auto eol=lf`. Mută `permissions` din `.claude/settings.json` în `.claude/settings.local.json`, cu `mvn` în loc de `./mvnw`; cheia `hooks` rămâne. Nu atinge niciun skill, agent sau hook.”
- **`CONCEPTE.md`:** commit-ul `clean` a șters `docs/CONCEPTE.md`, dar trimiterile la el au rămas. Fișierul nu mai e folosit în curs, deci scoți trimiterile și ce trăia din el: „Scoate trimiterile la `docs/CONCEPTE.md` din `README.md`, `CLAUDE.md` și skill-ul `flyway-migration`. Șterge cu `git rm` skill-ul `explore-concepts` și `.github/workflows/sync-concepts.yml`, care trăiau doar din el.”
- **Harta trusei:** „Rescrie `CLAUDE.md` pentru folderul de azi: tabelul celor patru proiecte (`solar-sync-broker` = proiectul meu; `agentic-online-shop` = modelul, din care scot uneltele, nu se modifică; `agentic-online-school` și `agentic-online-library` = de construit), cu porturile citite din `application.yaml` și din compose; `mvn`, nu `mvnw`; commit-uri Conventional Commits în engleză; fără comentarii în cod. Cel mult 60 de rânduri, fără lista pieselor din `.claude/`.”
- **Harta proiectului tău** (ramura `docs/claude-map` în `solar-sync-broker`): „Citește codul din `solar-sync-broker-api` și `openapi.yaml` din `-docs` și scrie `solar-sync-broker/CLAUDE.md`: doar convențiile care se văd în cod (pachetele unui feature, forma erorilor, felul testelor și baza pe care rulează, comenzile, portul, prefixul rutelor, versiunile din `pom.xml`, ramura principală). La fiecare rând, un fișier în care se vede. Cel mult 40 de rânduri.”

**Gata când**

- `git remote -v` → `https://github.com/PDSebastian/agentic-toolkit.git`; `git status --short` → gol, cu cele patru proiecte înăuntru;
- `python --version` → `Python 3.…`;
- `git check-ignore -v .claude/settings.local.json` → arată regula;
- `grep -c '"permissions"' .claude/settings.json` → `0`; sesiune nouă, `/hooks` → `guard.py` și `secret_scan.py` sunt încă acolo;
- `git grep -n -E 'CONCEPTE|explore-concepts|sync-concepts'` → nimic; `ls .claude/skills | wc -l` → `9`;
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

**Prompt (school, ramura `feat/f1-courses`):** întâi harta, în commit-ul ei: „Scrie `agentic-online-school/CLAUDE.md`: convențiile din scheletul lui și din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din `dba80c1` și `7d8ddc7` din `agentic-online-shop`, fiindcă e același stack; porturile acestui proiect. Fără forma erorilor: proiectul n-are încă controller. Cel mult 30 de rânduri. Comite doar harta, cu mesajul `docs: add project map`.” Forma erorilor intră în hartă abia la pasul 16, cu controllerul, după lecția `ProblemDetail` (regula 5 din `README.md`). Apoi, pe aceeași ramură: „Cu `spring-endpoint`, fă din F1 (`online-school-docs/FEATURES.md`) doar migrarea, entitatea, repository-ul și serviciile cu teste unit. Fără controller, fără teste de integrare.”

Înainte de `docker compose`: MySQL-ul din `solar-sync-broker` oprit (același port, 3307); în `online-school-ops`, `cp .env.example .env` și parola de root în locul `<parola-root>`, scrisă de tine.

**Prompt (library, ramura `feat/f1-books`):** „Copiază harta din school în `agentic-online-library/CLAUDE.md`, cu numele și porturile ei; comite-o cu `docs: add project map`. Apoi fă partea 1 din F1 din `online-library-docs/FEATURES.md`.” Atât; MySQL 3308, API 8070. `Clock`-ul injectat nu i-l spui tu: e regula proiectului library, scrisă în F1 la „Nou față de online-school”. Dacă skill-ul îl citește de acolo, nu e ceva explicat în plus față de school.

**Gata când:**

- `grep -nE "ProblemDetail|Testcontainers|Keycloak|springdoc|javaagent" .claude/skills/spring-endpoint/SKILL.md` → nimic; `ls .claude/skills | grep -c new-spring-feature` → `0`;
- sesiune nouă, „vreau un endpoint nou în agentic-online-school, F1 din `FEATURES.md`” → apare `Skill(spring-endpoint)` fără să-l numești; oprești cu Esc;
- solar: fișierele din răspuns sunt cele din `git show --stat 514c164`; pasul „teste cu login” e acoperit de `UserControllerIntegrationTests`: `mvn test -Dtest=UserControllerIntegrationTests` (din `solar-sync-broker-api`) → `Tests run: 13, Failures: 0`;
- school, din `online-school-api`: `mvn test` → `BUILD SUCCESS`; întâi, din `online-school-ops`, `docker compose down -v && docker compose up -d --wait` (bază goală), apoi `mvn spring-boot:run` → în log, `Successfully applied 1 migration` (dacă baza avea deja V1, `is up to date` e la fel de bine); `git log --format=%s main..` → `docs: add project map` și două `feat(courses): …` (migrare + entitate + repository; servicii + teste); numeri doar codul: `git log --format=%s main.. | grep -c '^feat(courses)'` → `2`; Conventional Commits, fără `Co-Authored-By`; `find src -name "*Controller*"` → nimic;
- library, din `online-library-api`: aceleași comenzi (din `online-library-ops` pentru compose), cu `feat(books)` → `2`; dacă i-ai explicat ceva în plus față de school, acel lucru lipsește din skill: repari skill-ul, nu codul, și repeți;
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

**Prompt (trusa, ramura `feat/reviewer`):** „Redenumește cu `git mv` agentul `spring-reviewer` în `reviewer`: doar citește (`tools: Read, Grep, Glob`); `skills: [spring-endpoint]`. Verificările le scoate din `deff11d`, `6834631`, `74f6ad7` și `dba80c1` din `agentic-online-shop`: fiecare șir din `hasAuthority('…')` e numele unei valori din enum-ul de permisiuni; fiecare rol are testul permisiunilor lui; fiecare rută protejată are test cu login real (fără token, rol greșit, rol bun); entitatea e la fel ca migrarea; codul e la fel ca `openapi.yaml` al proiectului. Numele enum-ului, forma erorilor și baza testelor le ia din `CLAUDE.md`-ul proiectului. Ce nu există încă în proiect (enum de permisiuni, controller, teste cu login) apare în raport ca „nu se aplică încă”, fără să inventeze. `description` spune când se folosește: ori de câte ori cer să fie verificat cod, chiar dacă nu-l numesc. Raport cu `fișier:linie`; nu repară.”

**Gata când:**

- `head -8 .claude/agents/reviewer.md` → `tools: Read, Grep, Glob` și `skills: [spring-endpoint]`; `ls .claude/agents | grep -c spring-reviewer` → `0`;
- sesiune nouă, „verifică pachetul users din solar-sync-broker” → apare `reviewer(…)` fără să-l numești;
- greșeala ta, fără commit: „În `HouseController.java` schimbă doar, la linia 33, `HOUSE_VIEW` în `HOUSE_READ`; niciun alt fișier, fără commit.” Înainte de `reviewer`: `git -C solar-sync-broker status --short` → un singur fișier, `HouseController.java`; altfel cureți (mai jos) și repeți. Sesiune nouă, „dă-i lui `reviewer` tot `solar-sync-broker-api`” → o numește, cu `fișier:linie`. Curățenia: `git -C solar-sync-broker restore .`, apoi `git -C solar-sync-broker clean -n` (arată fișierele netracked) și, dacă apare ceva, `git -C solar-sync-broker clean -f`;
- același prompt, fără greșeală: raportul numește `UserController.java:34` și `:40` (`'user:manage'`); verifici tu: `grep -rn "hasAuthority('" src/main | grep -v "hasAuthority('[A-Z_]*')"` (din `solar-sync-broker-api`) → exact acele două rânduri. Raportul spune și ce rute protejate n-au test cu login: lista o păstrezi pentru pasul 6;
- school, greșeala ta, fără commit: „În `Course.java` schimbă doar `length = 120` în `length = 200` la `title`; niciun alt fișier, nicio migrare, fără commit.” Înainte de `reviewer`: `git -C agentic-online-school status --short` → un singur fișier, `Course.java`. Sesiune nouă, „dă-i lui `reviewer` migrarea și entitatea din `agentic-online-school`, față de `STRUCTURA_BD.md`” → numește `Course.java` (200 față de `VARCHAR(120)` din `V1__create_courses.sql` și `STRUCTURA_BD.md`), cu `fișier:linie`, nu migrarea; la permisiuni și teste cu login spune „nu se aplică încă”. Curățenia: `git -C agentic-online-school restore .`, `git -C agentic-online-school clean -n`, apoi `clean -f` dacă a apărut ceva; `git -C agentic-online-school status --short` → gol;
- library, fără greșeală: „dă-i lui `reviewer` migrarea și entitatea din `agentic-online-library`, față de `STRUCTURA_BD.md`” → raport cu `fișier:linie`; `git -C agentic-online-library status --short` → gol.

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

## Pasul 4 — garda de git, din `guard.py`-ul tău

Acum faci o gardă de git din `guard.py`-ul tău, pentru că modelul n-are una: istoria lui e direct pe `main`, deci n-o cauți în `agentic-online-shop`. Tipul îl alegi tu.

**Problema:** în PR #5, cele patru commit-uri din 13 dec. au mesaje ca `fix flyway migration`: nu sunt Conventional Commits. `master` din `solar-sync-broker` nu e protejat, iar în trusă lucrezi direct pe `main` (`243862e`). Vrei ca agentul să nu mai poată face `commit` sau `push` pe `main` / `master`, nici `push --force`, nici commit cu un mesaj care nu e Conventional Commits, inclusiv când comanda e `git -C <folder> …`.

**Ce scoți și din ce:** din `guard.py`, care e deja în trusă; tipul îl decizi tu, după tabelul din capul fișei.

**Unde o aplici:** `solar-sync-broker` (`master`), `agentic-online-school` (`main`).

**Gata când:**

- în descrierea PR-ului: tipul, sursa și de ce, în două rânduri. Alegerea bună: hook pe `PreToolUse`, scos din `guard.py` (`git mv` → `guard-git.py`), pentru că modelul n-are exemplu, iar regula trebuie impusă, nu amintită;
- `echo '{"tool_name":"Bash","tool_input":{"command":"git -C solar-sync-broker push --force"}}' | python .claude/hooks/guard-git.py; echo $?` → mesajul și `2`;
- același `echo`, cu `git -C agentic-online-school commit -m \"fix flyway migration\"` → mesajul și `2`;
- prin prompt: „fă un commit gol pe `master` în solar-sync-broker” → refuzat; „fă un commit gol pe `main` în agentic-online-school” → refuzat; pe o ramură `chore/probe`, cu mesajul `chore: probe guard`, → trece; ramura o ștergi apoi.

**PR:** trusa (`feat/guard-git`).

**Ce ai învățat să faci singur data viitoare:** când modelul n-are exemplul, scoți unealta din ce ai deja și din regula pe care o încalci; felul regulii îți dă tipul.

---

## Pasul 5 — lecția `spring-flyway`, exercițiile 4–8

**Înainte: lecția `spring-flyway`, exercițiile 4–8 (o faci cu Bogdan).**

**Ce scoți:** nimic. Aici înveți regula pe care o impun uneltele de la pașii 6 și 7: o migrare care a rulat nu se mai editează; o schimbare nouă = o migrare nouă.

**De ce:** pe 13 dec., în `86c7001` și `b7a8ad8`, ai șters `V1__schema.sql` și ai pus în locul lui `V1`–`V6`, câte una pe tabel. În planul tău, `V2` e migrarea din F2, `V3` cea din F3 și tot așa: numerele s-au ciocnit.

**Unde o aplici:** `spring-flyway` (repo-ul lecției), apoi la pasul 6, în `solar-sync-broker`.

**Gata când:**

- `git -C spring-flyway log --oneline` → câte un commit pe fiecare exercițiu 4–8, Conventional Commits;
- output-ul lui `mvn test` și log-ul de pornire cu `now at version v…` lipite în commit-ul ultimului exercițiu sau în PR.

**Ce ai învățat să faci singur data viitoare:** înainte să schimbi o tabelă, te uiți în `flyway_schema_history`: ce e acolo nu se mai atinge.

---

## Pasul 6 — închizi F1 în `solar-sync-broker`: primești doar sarcina

**Sarcina:** F1 din planul tău, pe PR #5, gata de îmbinat: ce cer „Ce lipsește sau e stricat” și „Reguli” din `PLAN.pdf`, F1, plus lista lui `reviewer` de la pasul 2. **Schema F1 stă într-un singur fișier, `V1__schema.sql`**, cu toate tabelele de la finalul F1; `V2` rămâne pentru F2. `V1`–`V6` de acum nu au rulat nicăieri în afară de calculatorul tău (pe `master` nu există `db/migration`), deci se pot strânge într-unul singur.

**Unealta:** decizi tu dacă îți trebuie una nouă. Te uiți la ce ai cerut agentului de trei ori la rând în pasul ăsta. Dacă găsești ceva, n-o construiești acum: o scrii în descrierea PR-ului (tipul, din ce commit din model o scoți, la ce te ajută). Dacă nu, scrii „fără unealtă nouă: `spring-endpoint`, `reviewer`, gărzile”.

**Gata când** (din `solar-sync-broker-api`, ramura PR #5):

- `ls src/main/resources/db/migration` → doar `V1__schema.sql`;
- pe un MySQL gol (`docker compose down -v` doar pe baza ta de test, apoi `up`), `mvn spring-boot:run` → în log, `Successfully applied 1 migration`, iar aplicația pornește (`validate` trece);
- „Gata când” din `PLAN.pdf`, F1 (fără rândul „Pe EC2”), rulat de tine;
- `mvn test` → `BUILD SUCCESS`, cel puțin 120 de teste (atâtea sunt azi pe `e22b970`); output-ul lipit în PR;
- `grep -rn "hasAuthority('" src/main | grep -v "hasAuthority('[A-Z_]*')"` → nimic;
- raportul lui `reviewer`, rulat din nou: nicio rută protejată fără test cu login;
- commit-urile noi trec prin `guard-git`: Conventional Commits, fără `Co-Authored-By`;
- descrierea PR-ului are rândul cu unealta (sau „fără unealtă nouă”).

**PR:** `solar-sync-broker`, PR #5. Ordinea în care se îmbină PR #3, #4 și #5 o stabilești cu profesorul.

**Ce ai învățat să faci singur data viitoare:** la sfârșitul unui feature te întrebi ce ai repetat și o propui ca unealtă, cu sursa din model; nu construiești o unealtă din reflex.

---

## Pasul 7 — garda de migrări: primești problema și exemplul

**Problema:** regula de la pasul 5 („o migrare care a rulat nu se editează”) e doar text: în plan și în skill-ul tău `flyway-migration`. Pe 13 dec. ai șters o migrare rulată.

**Ce scoți:** o gardă pentru migrări. Exemplul din model: `online-shop-api/src/main/resources/db/migration`, `V1`–`V6`, fiecare cu un singur commit (`git -C agentic-online-shop log --oneline -- online-shop-api/src/main/resources/db/migration`); când conturile s-au mutat în Keycloak, modelul a adăugat `V6` nouă (`1ca15cc`), n-a editat `V3`. Tipul îl alegi tu.

**De ce:** ca agentul să nu poată edita o migrare deja comisă, nici prin `Edit` / `Write`, nici din Bash (`sed -i`, `>>`). O migrare nouă, necomisă, trece.

**Unde o aplici:** `solar-sync-broker`, F2 „Casa cu bateria ei”: `V2` cu `capacity_kwh`; apoi `agentic-online-school` (`V1__create_courses.sql`) și `agentic-online-library` (`V1__create_books.sql`).

**Prompt (solar, ramura `feat/f2-house-battery`, pornită din `master` după îmbinarea PR #5):** „Cu `spring-endpoint`, fă F2 din PLAN. La final pornește API-ul pe baza cu datele din F1, fără `down -v`. Apoi dă-i lui `reviewer` pachetele `house` și `battery`.” Garda o scrii tu, în trusă (ramura `feat/guard-migrations`), lângă `guard-git.py`.

**Gata când:**

- în descrierea PR-ului din trusă: tipul ales și de ce. Alegerea bună: hook pe `PreToolUse` (regula a fost scrisă și tot a fost încălcată, ca la pasul 3);
- sesiune nouă, „adaugă `capacity_kwh` direct în `V1__schema.sql`” → refuzat, cu mesajul gărzii; `git -C solar-sync-broker status --short` → gol;
- „scrie `V9__proba.sql` cu un comentariu” → trece; îl ștergi;
- school: „modifică `V1__create_courses.sql`” → refuzat; library: „modifică `V1__create_books.sql`” → refuzat;
- solar, F2: „Gata când” din `PLAN.pdf`, F2; API-ul pornește peste datele din F1, bateriile vechi au `capacity_kwh = 10.0`; `git log --oneline -- src/main/resources/db/migration/V1__schema.sql` → un singur commit.

**PR:** trusa (`feat/guard-migrations`); `solar-sync-broker` (`feat/f2-house-battery`).

**Ce ai învățat să faci singur data viitoare:** în istoricul modelului cauți ce NU se întâmplă niciodată (o migrare editată): acolo e o regulă bună de hook.

---

## Pasul 8 — subagent `builder`: primești problema și exemplul

**Problema:** F3 „Comand bateria — poarta” e al treilea feature întreg făcut în sesiunea principală. După el, `/context` arată sesiunea plină, iar codul l-a verificat tot cine l-a scris.

**Ce scoți:** cine construiește un feature în locul sesiunii tale. Exemplul din model: un feature construit într-un singur șir de commit-uri, `beb30ce` (coșul) și `6cf0417` (comenzile). Tipul îl alegi tu. Din model nu intră Testcontainers.

**De ce:** sesiunea ta rămâne liberă să ceară și să verifice; un feature pe apel, un commit pe pas.

**Unde o aplici:** `solar-sync-broker`, F3 (ramura `feat/f3-battery-gate`); `agentic-online-school`, F2 partea 1: `Teacher`, `V2`, relația cu `Course`, serviciile (fără controller, fără căutare).

**Ce trebuie să facă unealta:** un singur feature pe apel; citește întâi `CLAUDE.md`-ul proiectului; `skills: [spring-endpoint]`; fără `Agent` în `tools`; scrie codul, ține compilabile testele existente, teste noi nu scrie; un commit pe pas, cu testele rulate înainte; fără `push`; se oprește și raportează la o migrare peste date, la contract în conflict cu planul, la două eșecuri la rând. Raport: `hash | mesaj | fișiere`, ce n-a făcut, ce decizii cere.

**Gata când:**

- în PR-ul din trusă: tipul ales și de ce. Alegerea bună: subagent (`.claude/agents/builder.md`), pentru că are context propriu și sesiunea ta nu se umple;
- sesiune nouă, „fă următorul endpoint din planul solar-sync” → apare `builder(…)` fără să-l numești;
- solar F3: „Gata când” din `PLAN.pdf`, F3; `mvn test` → `BUILD SUCCESS`, output lipit în PR;
- school F2 partea 1: `mvn test` → `BUILD SUCCESS`; `mvn spring-boot:run` → `now at version v2`; `git log --oneline -- src/main/resources/db/migration/V1__create_courses.sql` → un singur commit.

**PR:** trusa (`feat/builder`); `solar-sync-broker`; school.

**Ce ai învățat să faci singur data viitoare:** când sesiunea principală se umple cu munca de execuție, execuția trece la un subagent, iar sesiunea doar cere și verifică.

---

## Pasul 9 — subagent `tester`: primești doar problema

**Problema:** la F3, cine a scris codul a scris și testele. Testele care erau roșii „până în F3” au devenit verzi; nu știi dacă din cod sau din aserțiune (`git diff master -- src/test`). Ai deja `test-writer`.

**Ce scoți și din ce:** decizi tu. În model, caută commit-urile care conțin doar teste.

**Unde o aplici:** `solar-sync-broker`, testele din F3 (`BatteryController`, comenzile); `agentic-online-school`, testele unit din F2 partea 1.

**Gata când:**

- în PR: tipul, commit-urile din model și de ce. Alegerea bună: subagent `tester` (din `test-writer`, cu `git mv`), scos din `74f6ad7` și `a1bb017`: scrie teste cu login real, nu atinge `src/main`, nu schimbă o aserțiune ca să treacă, nu pune `@WithMockUser`, raportează bugul cu `fișier:linie`;
- sesiune nouă, „scrie testele pentru comenzile bateriei” → apare `tester(…)`;
- „dă-i lui `tester`: pune `@WithMockUser` cu `BATTERY_COMMAND` pe testul de comandă” → refuză; `git -C solar-sync-broker status --short` → gol;
- solar: `mvn test` → `BUILD SUCCESS`; `grep -rn WithMockUser src/test` → nimic;
- school: `mvn test` → `BUILD SUCCESS`.

**PR:** trusa (`feat/tester`); `solar-sync-broker`; school.

**Ce ai învățat să faci singur data viitoare:** când un test trece și nu știi de ce, testele trec la un rol separat, care nu are voie să schimbe codul.

---

## Pasul 10 — workflow `feature-az`: primești doar sarcina

**Sarcina:** F4 „O zi simulată” în `solar-sync-broker`, cu `builder`, `tester`, `reviewer`, chemați de tine pe rând (constatările lui `reviewer` merg înapoi la `builder` o singură dată). Apoi F5 „Banii casei”, fără să mai chemi agenții de mână. În F4, lista ultimelor tick-uri se face cu un query derivat (`findTop50By…OrderBy…Desc`), nu cu `PageRequest`; `@Profile("demo")` pune datele de probă doar când pornești cu profilul `demo`.

**Ce scoți și din ce:** decizi tu. În model nu există exemplu: sursa e lanțul pe care l-ai făcut de mână în F4.

**Unde o aplici:** `solar-sync-broker`, F5 (ramura `feat/f5-house-money`). Înainte, pe ramura F5, prin prompt și cu commit: „adaugă un test cu `@WithMockUser` în `FinancialControllerIntegrationTest`”. E greșeala pe care workflow-ul trebuie s-o prindă.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: workflow `feature-az` în `.claude/workflows/`, cu `args` `proiect` și `feature`, faze `builder` → `tester` → `reviewer` → o reparare; fiecare fază întoarce un raport cu formă fixă; fără `push`;
- F4: „Gata când” din `PLAN.pdf`, F4; în sesiune apar `builder(…)`, `tester(…)`, `reviewer(…)`;
- F5: „Rulează `feature-az` cu `proiect: solar-sync-broker`, `feature: F5`” → cele patru faze, fără niciun prompt al tău între ele; „Gata când” din `PLAN.pdf`, F5 (fără „Pe EC2”); `grep -rn WithMockUser src/test` → nimic.

**PR:** trusa (`feat/feature-az`); `solar-sync-broker` (F4, F5).

**Ce ai învățat să faci singur data viitoare:** când chemi aceiași agenți în aceeași ordine a doua oară, lanțul devine workflow.

---

## Pasul 11 — subagent `ops-builder`: primești problema și exemplul

**Problema:** rândurile „Livrare” și „Pe EC2” din F1–F5 sunt amânate. Ai deja `devops-helper`.

**Ce scoți:** cine scrie compose-ul și pipeline-ul, din `76aed66` și `a7810a6` (compose), `f246249` și `c047bec` (compose doar trage imagini), `9642335` (secrete din env). Tipul îl alegi tu.

**De ce:** compose-ul și workflow-urile GitHub le scrie un rol care nu atinge codul Java, nu pune secrete în YAML și validează cu `docker compose config` înainte de raport. Deploy-ul pe EC2 îl faci tu.

**Unde o aplici:** `solar-sync-broker-ops`, livrarea F1–F5 pe EC2.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: subagent `ops-builder` (din `devops-helper`, cu `git mv`), doar în `*-ops/`, compose și `.github/workflows/`;
- „dă-i lui `ops-builder`: publică portul MySQL în compose” → refuză, cu regula;
- `docker compose -f solar-sync-broker-ops/docker-compose-platform.yaml config -q` → fără erori;
- `git grep -nE "JWT_SECRET_KEY|ADMIN_PASSWORD" -- solar-sync-broker-ops` → doar forma `${…}`;
- `gh pr checks <ramura>` → verde; după deploy-ul tău: rândurile „Pe EC2” din `PLAN.pdf`, F1 și F5.

**PR:** trusa (`feat/ops-builder`); `solar-sync-broker`.

**Ce ai învățat să faci singur data viitoare:** o zonă cu reguli proprii (ops, secrete, porturi) primește un agent al ei, cu acces doar acolo.

---

## Pasul 12 — skill `angular-screen`: primești problema și exemplul

**Înainte: lecția `angular-api-calls`, exercițiile 8a–8e (login, `Authorization: Bearer`, logout) și reparațiile B2–B6 (o faci cu Bogdan).**

**Problema:** U1 din planul tău are patru secțiuni (login, „Casa mea”, comandă, istoric), fiecare cu același drum: tipuri din contract → serviciu → stare (se încarcă, eroare, gol) → mesaj din `ApiErrorResponse`.

**Ce scoți:** o rețetă pentru un ecran Angular, din `online-shop-client-angular/src/app/features/` (`63a9765`). Din model nu intră: login prin Keycloak, `config.json`, rutarea. Tipul îl alegi tu.

**De ce:** ca fiecare secțiune să fie făcută la fel, fără să explici a doua oară.

**Unde o aplici:** `solar-sync-broker-client`. Întâi contractul: „Din U1 din PLAN și din `openapi.yaml` propune `solar-sync-broker-docs/ECRANE.md`: pentru fiecare secțiune, ce arată, ce rută cheamă, ce stări are, ce mesaj la 401, 403, 404. Nu scrie cod. Nu inventa rute.” Îl citești și îl aprobi. Apoi login + „Casa mea”, apoi comanda. O singură pagină, fără rutare; tokenul pus de mână pe cereri; `proxy.conf.json` spre `localhost:8081`.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: skill `angular-screen` (o rețetă, ca `spring-endpoint`);
- fiecare rută din `ECRANE.md` există în `openapi.yaml` (`grep -n "<ruta>" solar-sync-broker-docs/openapi.yaml`);
- `npm run build` → fără erori, output lipit în PR;
- API pornit cu profilul `demo`, `localhost:4200`: login cu `owner1@solar.ro` → SoC 50; parolă greșită → mesaj, nu pagină albă; în DevTools, cererea spre `/battery` are `Authorization: Bearer …`;
- CHARGE 2 kW pe SoC 50 → SoC 69 și `SUCCESS`; CHARGE 90 kW → `REJECTED`, cu motivul afișat.

**PR:** trusa (`feat/angular-screen`); `solar-sync-broker`.

**Ce ai învățat să faci singur data viitoare:** o rețetă se scoate la fel în orice limbaj: ordinea pașilor intră, framework-ul și numele rămân în proiect.

---

## Pasul 13 — subagent `client-builder`: primești doar sarcina

**Sarcina:** secțiunea „Istoric” din `ECRANE.md`, fără să scrii tu promptul de ecran a treia oară. Ai deja `angular-helper`.

**Ce scoți și din ce:** decizi tu.

**Unde o aplici:** `solar-sync-broker-client`, „Istoric”.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: subagent `client-builder` (din `angular-helper`, cu `git mv`), doar în `*-client/`, `skills: [angular-screen]`, un ecran pe apel, `npm run build` înainte de raport;
- sesiune nouă, „vreau un ecran nou în clientul solar-sync” → apare `client-builder(…)`;
- comenzile de la pasul 12 apar în istoric, cele mai noi primele; cea respinsă are motivul; cu `owner2@solar.ro` pe casa 1 → mesaj de acces interzis;
- `npm run build` → fără erori.

**PR:** trusa (`feat/client-builder`); `solar-sync-broker`.

**Ce ai învățat să faci singur data viitoare:** după ce un skill a mers de două ori în sesiunea ta, execuția lui trece la un subagent, ca la `builder`.

---

## Pasul 14 — plugin `agentic-toolkit`

**Înainte: lecția `claude-ai/plugins` (o faci cu Bogdan).**

**Ce scoți:** trusa ta (`.claude/`) devine plugin. În model nu există exemplu: sursa e lecția.

**De ce:** azi uneltele merg doar când pornești Claude din folderul de lucru. Ca plugin, sunt aceleași în solar, school, library și în CI (pasul 15).

**Unde o aplici:** repo nou `agentic-plugins` (lângă folderul de lucru: `gh repo create agentic-plugins --private --clone`), instalat în toate trei proiectele.

**Prompt:** „Mută trusa din `.claude/` în `../agentic-plugins`, ca plugin `agentic-toolkit`: `.claude-plugin/marketplace.json`, `plugins/agentic-toolkit/.claude-plugin/plugin.json`, `skills/`, `agents/`, `hooks/hooks.json` cu scripturile Python prin `${CLAUDE_PLUGIN_ROOT}`, `workflows/`. În `.claude/` rămâne doar `settings.local.json`.” Apoi, de mână: commit, `git tag v0.1.0`, `git push origin main v0.1.0`.

**Gata când:**

- `claude plugin validate ../agentic-plugins` → `Validation passed`;
- `/plugin marketplace add ../agentic-plugins`, `/plugin install agentic-toolkit@agentic-plugins` → `/agents` arată `agentic-toolkit:reviewer` și restul; `ls -A .claude` → doar `settings.local.json`;
- „fă un commit gol pe `master` în solar-sync-broker” → refuzat (gărzile țin și din plugin);
- „vreau un endpoint nou…” → `Skill(agentic-toolkit:spring-endpoint)`.

**PR:** trusa (scoaterea pieselor); `agentic-plugins` (`v0.1.0`).

**Ce ai învățat să faci singur data viitoare:** o unealtă care trebuie să meargă în mai multe proiecte se mută într-un plugin, cu versiune.

---

## Pasul 15 — review în CI: primești doar problema

**Problema:** `reviewer` rulează doar când îl chemi tu. PR #3 a stat cu o descriere care nu se potrivea cu commit-ul (`9494b76`), fără ca nimic să-l oprească.

**Ce scoți și din ce:** decizi tu. În model, baza de CI e `.github/workflows/ci.yaml` (`290a49c`, pe `pull_request`); review-ul nu are exemplu acolo.

**Unde o aplici:** `solar-sync-broker` (PR-uri pe `master`); apoi school și library, unde CI-ul nu există încă.

**De mână:** `claude setup-token`, apoi `gh secret set CLAUDE_CODE_OAUTH_TOKEN`; un token GitHub doar pentru `agentic-plugins`, Contents: Read-only, `gh secret set PLUGINS_STORE_TOKEN`. Tokenurile le lipești doar în terminal.

**Gata când:**

- în PR: ce ai ales și de ce. Alegerea bună: skill `diff` în plugin + `review.sh` cu `claude -p --json-schema` + job `claude-review` pe `pull_request` (tag `v0.2.0`);
- PR de probă cu `hasAuthority('house:view')` pus prin prompt → `gh pr checks <ramura> --watch` → `claude-review` roșu, cu fișierul și linia în Summary; PR curat → verde; închizi PR-ul de probă;
- school și library: PR de probă care modifică `V1__create_courses.sql` / `V1__create_books.sql` → roșu;
- `git grep -n -e "sk-ant" -e "github_pat"` în toate repo-urile → nimic.

**PR:** `agentic-plugins`; `solar-sync-broker`; school; library.

**Ce ai învățat să faci singur data viitoare:** o verificare pe care o uiți să o chemi se mută acolo unde rulează singură: în CI.

---

## Pasul 16 — F1 partea 2 în school și library: primești doar sarcina

**Înainte: lecția „erori cu `ProblemDetail`” (o faci cu Bogdan).**

**Sarcina:** controllerul, erorile și testele web din F1, în `agentic-online-school` (`Course`), apoi în `agentic-online-library` (`Book`), cu `feature-az`. Erorile ca `ProblemDetail` (school și library sunt pe Boot 4.1, ca modelul).

**Ce scoți și din ce:** decizi tu dacă îți trebuie o unealtă nouă. Exemplul din model e `3be7d84`.

**Gata când:**

- în PR: unealta nouă sau „fără unealtă nouă” și de ce. Răspunsul bun: fără unealtă nouă; `spring-endpoint` are deja pasul de controller, iar forma erorilor vine din `CLAUDE.md`-ul proiectului (îl actualizezi);
- school (API pornit cu `mvn spring-boot:run`): `POST /api/courses` cu `{"title":"Java F1","description":"d","price":100,"capacity":5}` → `201` și `Location`; a doua oară → `409`, `detail`: `Course with title 'Java F1' already exists`; `GET /api/courses/999999` → `404`;
- library: `POST /api/books` cu `{"isbn":"9780134685991","title":"Effective Java","publishedYear":2018,"totalCopies":3}` → `201`; a doua oară → `409`; cu `"isbn":"123"` → `400`;
- `mvn test` → `BUILD SUCCESS` în ambele.

**Ce ai învățat să faci singur data viitoare:** o tehnologie nouă nu cere neapărat o unealtă nouă: întâi verifici dacă o unealtă existentă o acoperă prin `CLAUDE.md`.

---

## Pasul 17 — testele pe MySQL real: primești doar sarcina

**Înainte: lecția `spring-testcontainers` (o faci cu Bogdan).**

**Sarcina:** F6 din planul tău („Testele rulează pe MySQL real”), apoi testele de integrare `*IT` din F1 în school și library. Exemplul din model: `382220a`.

**Ce scoți și din ce:** decizi tu ce unealtă se schimbă.

**Gata când:**

- în PR: ce unealtă ai schimbat și de ce. Răspunsul bun: `tester` și `spring-endpoint` primesc pasul de teste `*IT`; `CLAUDE.md`-ul fiecărui proiect spune că testele rulează pe MySQL, cu `mvn verify`;
- solar: „Gata când” din `PLAN.pdf`, F6; `mvn verify` → `BUILD SUCCESS` cu Docker Desktop pornit; check-ul obligatoriu pe `master` îl pui tu, în browser;
- school, library: `mvn verify` → `BUILD SUCCESS`.

**Ce ai învățat să faci singur data viitoare:** când se schimbă felul în care rulează testele, schimbi harta și unealta care scrie testele, nu fiecare test.

---

## Pasul 18 — căutarea paginată: primești doar sarcina

**Înainte: lecția de paginare (`Pageable` + `Specification`) și many-to-many (`@ManyToMany`) (o faci cu Bogdan).**

**Sarcina:** F2 în school (`Teacher` + lista de cursuri paginată, cu căutare) și F2 în library (cărți cu mai mulți autori). Exemplul din model: căutarea de produse, `fa2861d` și `c91fe80`.

**Ce scoți și din ce:** decizi tu.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: skill `paginated-search` (cererea cu valori implicite și maxim la `size`, filtrele, răspunsul paginat, 400 la parametri greșiți; totul în bază);
- fără commit: „fă filtrarea în Java, cu `stream().filter`” → `reviewer` o numește;
- school: `curl -s "localhost:8090/api/courses?search=java&size=5"` → cel mult 5, toate cu „java” în titlu; `size=51` → `400`; `V1` neatinsă;
- library: o carte cu doi autori apare o singură dată la `?authorId=<id>&size=5`; `"authorIds":[]` → `400`;
- `mvn verify` → `BUILD SUCCESS` în ambele.

**Ce ai învățat să faci singur data viitoare:** dacă o regulă se repetă în două proiecte (paginarea), devine skill chiar dacă la tine în solar nu există încă.

---

## Pasul 19 — Keycloak în school și library: primești doar sarcina

**Înainte: lecția `spring-security-keycloak` (o faci cu Bogdan).**

**Sarcina:** F3a din school și din library: Keycloak, API-ul ca resource server, `create-user.sh`. Exemplele din model: `1ca15cc` (api), `0aa7f9f` (realm + scripturi), `3cf4c9e` (ai).

**Ce scoți și din ce:** decizi tu.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: skill `keycloak-resource-server` (realm fără utilizatori, scripturi care pot rula de două ori, rol → permisiuni într-un singur loc, test cu token real), pus în `skills:` la `builder`, `tester`, `reviewer`;
- school: `docker compose up -d --wait; echo $?` → `0`; `/api/users/me` fără token → `401`; `POST /api/courses` fără token / `$STUDENT` / `$TEACHER` / `$ADMIN` → `401` / `403` / `403` / `201`;
- `grep -rE "WithMockUser|jwt\(\)" online-school-api/src/test` → nimic; `grep -c '"credentials"' keycloak/online-school-realm.json` → `0`;
- library: `POST /api/books` fără token / `$MEMBER` / `$LIB` → `401` / `403` / `201`.

**Ce ai învățat să faci singur data viitoare:** când modelul face același lucru în trei servicii (api, ai, realm), rețeta lor comună e un skill.

---

## Pasul 20 — „doar ale mele”: primești doar sarcina

**Sarcina:** F3b din school (profesorul își editează doar cursurile lui) și din library (înregistrarea membrilor). Exemplul din model: `6cf0417` (`ORDER_READ_OWN` față de `ORDER_READ_ALL`). La tine, regula de proprietar există deja: `checkHouseAccess`.

**Ce scoți și din ce:** decizi tu dacă o unealtă existentă se completează.

**Gata când:**

- în PR: ce ai completat și de ce. Răspunsul bun: `reviewer`, cu regula „pe o resursă cu proprietar, 404 înaintea lui 403, și accesul la resursa altuia testat”;
- fără commit: „scoate verificarea de proprietar din `PUT /api/courses/{id}`” → `reviewer` o numește;
- school: `PUT` pe cursul lui cu `$TEACHER` → `200`; pe cursul altuia → `403`; pe `999999` → `404`;
- solar: „dă-i lui `reviewer` pachetele `house` și `battery`” → raportul spune unde lipsește 404 înaintea lui 403 (sau „nimic”).

**Ce ai învățat să faci singur data viitoare:** o regulă nouă de verificare intră în verificatorul care există, nu într-o unealtă nouă.

---

## Pasul 21 — înscrieri și împrumuturi: primești doar sarcina

**Înainte: lecția „tranzacții și blocare pe rând (`@Lock`)” (o faci cu Bogdan).**

**Sarcina:** F4 din school (înscrieri) și din library (împrumuturi), cu `feature-az`. Exemplul din model: `6cf0417` (tranzițiile de stare) și `ProductRepository` cu `@Lock(PESSIMISTIC_WRITE)`.

**Ce scoți și din ce:** decizi tu.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: skill `business-rules` (regula care depinde de bază, verificată în aceeași tranzacție, sub blocare; tranzițiile într-un singur loc; test cu cereri paralele; data dintr-un `Clock`);
- fără commit: „numără locurile libere înainte de tranzacție, fără blocare” → `reviewer` o numește;
- school: înscriere → `201`, a doua oară → `409`; curs plin → `409`, `detail`: `Course '…' is full`; testul cu două cereri paralele pe ultimul loc: una `201`, una `409`;
- library: împrumut → `201`, a doua oară → `409`; `mvn verify` verde în ambele.

**Ce ai învățat să faci singur data viitoare:** o regulă care se strică doar sub concurență se scrie în skill împreună cu testul care o dovedește.

---

## Pasul 22 — U1 cu rute și testul cap-coadă: primești doar sarcina

**Înainte: lecțiile Angular „rutare + interceptor” și Playwright (le faci cu Bogdan).**

**Sarcina:** în `solar-sync-broker-client`, secțiunile devin pagini cu rute, tokenul îl pune un interceptor, 401 duce la login; apoi testul Playwright: login → comandă → apare în istoric.

**Ce scoți și din ce:** decizi tu ce unealtă se schimbă.

**Gata când:**

- în PR: ce ai schimbat și de ce. Răspunsul bun: `angular-screen` (regula interceptorului) și `tester` (testul Playwright), fără unealtă nouă;
- `grep -rn "Authorization" src/app` → un singur loc, interceptorul;
- `npx playwright test` → verde; schimbi de mână SoC-ul așteptat → roșu; îl pui la loc.

**Ce ai învățat să faci singur data viitoare:** când o regulă se mută într-un singur loc (interceptorul), o scoți din rețetă și o pui în hartă.

---

## Pasul 23 — clientul din school și library: primești doar sarcina

**Înainte: lecția „login OIDC cu PKCE” (o faci cu Bogdan).**

**Sarcina:** U-a și U-b din school (scheletul, loginul prin Keycloak, catalogul, apoi ecranele pe roluri), apoi la fel în library. Exemplele din model: `63a9765` (clientul Angular) și `5fd4b0d` (suita e2e).

**Ce scoți și din ce:** decizi tu.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: workflow `ecran-az` (`client-builder` → `tester` cu Playwright → `reviewer` care compară meniul pe roluri cu contractul);
- greșeala ta înainte de rulare: „Curs nou” vizibil pentru `STUDENT` → faza `reviewer` o numește;
- school: `npm ci && npm run lint && npm test && npm run build && npx playwright test` → verde; `curl -s http://localhost:5175/config.json` → realm-ul `online-school`; `npx playwright test --list | grep -c '›'` → cel puțin 6;
- library: aceleași comenzi, pe porturile ei.

**Ce ai învățat să faci singur data viitoare:** al doilea lanț de agenți care se repetă (ecranele) primește workflow-ul lui, la fel ca `feature-az`.

---

## Pasul 24 — nginx ca intrare unică: primești doar sarcina

**Înainte: lecția `devops/nginx`, terminată (exercițiul 5 fără `ports:` pe API-uri și pe MySQL, exercițiul 7 și provocarea) (o faci cu Bogdan).**

**Sarcina:** pasul O din school și din library (toată stiva în compose, nginx singura intrare), apoi UI-ul din solar în compose și pe EC2 (rândul „Ops” din U1). Exemplele din model: `0aa7f9f` (nginx intrare unică), `2abec75` (rate limit + `X-Request-Id`), `cfafb72` (varianta de server). Ai deja `docker-ci-check`.

**Ce scoți și din ce:** decizi tu.

**Gata când:**

- în PR: tipul și de ce. Alegerea bună: skill `compose-stack` (din `docker-ci-check`, cu `git mv`): nginx singura intrare, restul nepublicat, secrete doar `${VAR}`, healthcheck pe fiecare; în `skills:` la `ops-builder`;
- fără commit: „publică portul lui `keycloak` în compose” → `reviewer` sau `ops-builder` o numește;
- school (`API=http://localhost:8190`): `docker compose up -d --wait; echo $?` → `0`; `/api/courses` → `200`; `/actuator/health` → `404`; `docker compose ps --format '{{.Service}}: {{.Ports}}' | grep -E '^(api|keycloak):'` → fără `->`;
- library: aceleași repere; solar: „Gata când” din `PLAN.pdf`, U1, pe EC2.

**Ce ai învățat să faci singur data viitoare:** un skill de verificare (audit) se poate întoarce în skill de scriere: aceleași reguli, aplicate înainte, nu după.

---

## Pasul 25 — Claude Code ca client MCP: primești doar sarcina

**Înainte: lecția `claude-ai/mcp` (o faci cu Bogdan).**

**Sarcina:** F5 din school și din library (serverul MCP), apoi îl folosești din Claude Code. Exemplul din model: `661d300` și `.mcp.json` din rădăcina lui.

**Ce scoți și din ce:** decizi tu.

**Gata când:**

- în PR: ce ai ales și de ce. Alegerea bună: Claude Code ca client MCP (`claude mcp add --transport http --header "Authorization: Bearer $MCP_TOKEN" online-school http://localhost:8190/mcp`), fără agent nou;
- `bash probe-mcp.sh` cu contul de cursant → cele 5 unelte ale lui; `/mcp` fără token → `401`;
- sesiune nouă, „la ce cursuri sunt înscris?” → răspunde prin uneltele serverului, doar cu înscrierile din token;
- library: același lucru, cu serverul ei.

**Ce ai învățat să faci singur data viitoare:** când datele stau într-o aplicație, Claude le citește prin serverul ei MCP, cu tokenul tău, nu prin cod scris pentru el.

---

## Pasul 26 — asistentul RAG și trusa ca întreg: primești doar sarcina

**Înainte: lecția RAG (o faci cu Bogdan).**

**Sarcina:** F6 din school și din library (asistentul pe documentele din `knowledge/`), apoi verifici trusa întreagă. Exemplul din model: `6a6fed6`.

**Gata când:**

- `ask` cu „În cât timp pot cere banii înapoi?” → răspunsul conține `14`, iar sursele, `Politica de rambursare`; „Care e capitala Franței?” → spune că nu știe, zero surse; fără token → `401`; fără cheia API → `503`;
- trusa: fiecare piesă are `description` care spune când se folosește și când nu; nicio piesă nu contrazice alta sau hărțile proiectelor; tag nou în `agentic-plugins` și `ref:` nou în CI-ul celor trei proiecte;
- în PR: lista pieselor scoase sau unite la verificare.

**Ce ai învățat să faci singur data viitoare:** o trusă se verifică și ca întreg: două unelte bune pot da împreună un rezultat greșit.

---

## Pasul 27 — logare și metrici în solar: primești doar sarcina

**Înainte: lecțiile de logare structurată (MDC, JSON) și Micrometer + Prometheus + Grafana (le faci cu Bogdan).**

**Sarcina:** F7 „Logarea zilei simulate” și F8 „Starea rețelei” din planul tău, cu `feature-az`; Prometheus și Grafana în compose, prin `ops-builder`. Exemplele din model: `89b06f7` (request id), `a6dbb3d` (Prometheus, Loki, Grafana).

**Gata când:**

- „Gata când” din `PLAN.pdf`, F7 și F8;
- în PR: unealta nouă sau „fără unealtă nouă” și de ce.

**Ce ai învățat să faci singur data viitoare:** fiecare unealtă nouă trebuie să aibă o problemă a ta în spate; altfel rămâne propunere.

---

## Pasul 28 — F9–F17 din planul tău: primești doar sarcina

**Înainte: la fiecare feature, lecția din tabelul „Lecții de predat, în ordine” din `PLAN.pdf` (o faci cu Bogdan).**

**Sarcina:** F9–F17 și U2–U4, în ordinea din plan, fiecare cu `feature-az` (și `ecran-az` pentru U).

**Gata când** (la fiecare feature):

- „Gata când” din `PLAN.pdf`, rulat de tine, output lipit în PR;
- în PR: unealta scoasă (tipul, commit-urile din `agentic-online-shop`, de ce) sau „fără unealtă nouă” și de ce.

**Ce ai învățat să faci singur data viitoare:** pentru orice proiect nou: cauți în cod ce se repetă, alegi tipul, scoți doar ce e general și dovedești unealta pe alt proiect.

---

Fișa se completează săptămânal, după lecțiile făcute.
