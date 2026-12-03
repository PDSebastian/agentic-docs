# Pașii

Regulile și ordinea sunt în `README.md`. Aici: start, A, B, C, F2.

- **Pas:** Prompt · Gata când · Ce s-a repetat? · PR.
- **Unealtă:** Scoasă din · Prompt · Proba piesei · Folosită în · PR.
- Un pas cu „**Înainte: lecția …**” așteaptă lecția.

Promptul e ținta: îl spui cu cuvintele tale. Comenzile: Git Bash, din folderul de lucru dacă nu scrie altfel. `J='Content-Type: application/json'`. Codul HTTP al unei cereri: `curl -s -o /dev/null -w '%{http_code}\n' <adresa>`.

---

## Start — folderul de lucru și hărțile

Nimic nou. Bifezi pe rând.

**De mână**

- [ ] Remote-ul trusei: `git remote set-url origin <adresa cu agentic-toolkit>`.
- [ ] Proiectele vechi ies din cale: `mkdir ../proiecte-vechi`, apoi `mv online-school online-shop ../proiecte-vechi/`. `solar-sync-broker/` rămâne.
- [ ] Clonezi înăuntru: `git clone https://github.com/PDSebastian/agentic-online-shop` (la fel `-school` și `-library`).
- [ ] Oprești atribuirea, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }`.
- [ ] `agentic-docs` (fișa asta) stă în afara folderului de lucru.
- [ ] De acum și în trusă: ramură + PR, nu direct pe `main`.

**Prin prompt** (ramura `chore/start` în trusă)

- **Configurația:** „`.gitignore` devine listă albă: `/*`, apoi rămân doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `README.md`, `.claude/`, `.github/`; `.claude/settings.local.json` e ignorat. Adaugă `.gitattributes` cu `* text=auto eol=lf`. Mută `permissions` din `.claude/settings.json` în `.claude/settings.local.json`, cu `mvn` în loc de `./mvnw`; cheia `hooks` rămâne. Nu atinge niciun skill, agent sau hook.”
- **`CONCEPTE.md`:** commit-ul `clean` a șters `docs/CONCEPTE.md`, dar trimiterile au rămas. Ceri una din două: fișierul înapoi, sau scoase trimiterile (`README.md`, `CLAUDE.md`, `flyway-migration`) și cele două piese care trăiau din el (`explore-concepts`, `sync-concepts.yml`).
- **Harta:** „Rescrie `CLAUDE.md` pentru folderul de azi: tabelul celor patru proiecte (`solar-sync-broker` = proiectul meu, cu harta lui; `agentic-online-shop` = model, doar de citit; `agentic-online-school` și `agentic-online-library` = de construit), cu porturile citite din `application.yaml` și din compose; `mvn`, nu `mvnw`; commit-uri Conventional Commits în engleză; fără comentarii în cod. Cel mult 60 de rânduri, fără lista pieselor din `.claude/`.”
- **Harta proiectului tău** (ramura `docs/claude-map` în `solar-sync-broker`): „Citește codul din `solar-sync-broker-api` și `openapi.yaml` din `-docs` și scrie `solar-sync-broker/CLAUDE.md`: doar convențiile care se văd în cod (pachetele unui feature, forma erorilor, felul testelor și baza pe care rulează, comenzile, portul, prefixul rutelor, versiunile din `pom.xml`, ramura principală). La fiecare rând, un fișier în care se vede. Fără «ar trebui». Cel mult 40 de rânduri.”

**Gata când**

- `git remote -v` → `agentic-toolkit`; `git status --short` → gol, cu cele patru proiecte înăuntru;
- `git check-ignore -v .claude/settings.local.json` → arată regula;
- `grep -c '"permissions"' .claude/settings.json` → `0`; sesiune nouă, `/hooks` → `guard.py` și `secret_scan.py` sunt încă acolo;
- `git grep -n CONCEPTE` → nimic (sau fișierul e la loc);
- `wc -l CLAUDE.md` → cel mult 60;
- harta ta: `grep -n "port" solar-sync-broker/solar-sync-broker-api/src/main/resources/application.yml` → `8081`, ca în ea; `ls solar-sync-broker/solar-sync-broker-api/src/main/java/ro/mycode/solarsyncbroker/house` → pachetele din hartă (`dtos`, `service`, …).

**La ce te uiți** (nu repari): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi: e primul rând din lista ta de reguli încălcate.

**PR:** trusa (`chore/start`); `solar-sync-broker` (`docs/claude-map`).

---

## Pasul A — în `solar-sync-broker`, doar cu ce știi

Planul tău, F1 „Contul meu”. Nou e doar forma uneltelor.

Ramura de lucru: `feat/f1-contul-meu`, făcută din `fix/b3-battery-config-persist` (PR #4, care conține #3), cu `fix/flyway-baseline-on-migrate` (PR #5) îmbinată în ea. După îmbinare, `BatteryCommandServiceIT` nu mai compilează (folosește numele vechi `HouseAccessDeniedHandler`): primul tău prompt îl repară. Pornești când `mvn test` e verde.

### A.1 `GET /api/v1/auth/me`

- **Prompt:** „Fă `GET /api/v1/auth/me` din `solar-sync-broker-docs/openapi.yaml`, cu regulile din F1 din PLAN. Convențiile sunt în `CLAUDE.md`-ul proiectului. Teste în stilul proiectului, cu login real. Un commit, fără push.”
- **Gata când** (din `solar-sync-broker-api`; comenzile și `tok` sunt în `PLAN.pdf`, F1):
  - `mvn test` → `BUILD SUCCESS`;
  - `/auth/me` fără token → `401`; cu tokenul tău → `200`, cu contul tău;
  - `git log --oneline -1` și `git show --stat HEAD` = ce spune raportul agentului.

### A.2 `POST /api/v1/users`

- **Prompt:** „Fă `POST /api/v1/users` din `openapi.yaml`, cu regulile din F1 din PLAN; calea veche `/api/v1/user/add` dispare. Aceleași convenții, aceleași teste.”
- **Gata când:**
  - `mvn test` → `BUILD SUCCESS`;
  - cele trei cereri pe `/users` din `PLAN.pdf`, F1: cu tokenul unui `USER` → `403`; cu al adminului → `201`, cu corp; cu `"userType":"ADMIN"` → `400`;
  - `grep -rn "user/add" src` → nimic.
- Dacă adminul primește `403`: îi lipsesc permisiunile (tot F1 din planul tău); le ceri întâi.
- **Ce s-a repetat?** Cele două prompturi și cele două `git show --stat`, alături: contract → DTO → service + test unit → controller + permisiune → test cu login real. A treia oară nu-i mai explici → A.3.

### A.3 Unealta: skill `spring-endpoint`

- **Scoasă din:** A.1 + A.2. Ramură în trusă: `feat/spring-endpoint`.
- **Prompt:** „Din cele două endpoint-uri făcute în `solar-sync-broker` scoate skill-ul `spring-endpoint`: pașii, în ordine, fiecare cu commit-ul lui. Skill-ul descrie procesul. Convențiile (pachete, forma erorilor, felul testelor, comenzile, versiunile) le ia din `CLAUDE.md`-ul proiectului și din codul care există acolo; nu le scrie în skill. Fără cuvinte din domeniu. `description` spune când se folosește. Am deja `new-spring-feature` pe aceeași sarcină: rămâne un singur skill, cu `git mv`.”
- **Proba piesei:**
  - se încarcă singură: sesiune nouă, „vreau un endpoint nou, lista de utilizatori” → apare `Skill(spring-endpoint)`; oprești acolo (Esc);
  - prinde o greșeală: prin prompt, fără commit, „fă `POST /api/v1/users` să răspundă 201 fără corp”; sesiune nouă: „verifică pachetul `users` față de skill-ul spring-endpoint” → o numește; `git -C solar-sync-broker restore .`;
  - `ls .claude/skills | grep -c new-spring-feature` → `0`.
- **Folosită în:** school și library (pasul B); următorul feature din planul tău (F2).

### A.4 Unealta: subagent `reviewer`

- **Scoasă din:** A.2. `'ADMIN'` nu exista în `UserPermissions`, ca `house:view` din review (B1, trei runde). Câte altele mai sunt? Cine a scris nu verifică.
- **Prompt:** „Redenumește cu `git mv` agentul `spring-reviewer` în `reviewer` și adu-l la zi: doar citește (`tools: Read, Grep, Glob`); `skills: [spring-endpoint]`; compară codul cu `openapi.yaml` al proiectului și verifică dacă fiecare șir din `hasAuthority('…')` există în enum-ul de permisiuni; convențiile le ia din `CLAUDE.md`-ul proiectului (scoate VIEW/MANAGE, PATCH și numele proiectelor vechi); raport cu `fișier:linie`; nu repară.”
- **Proba piesei:**
  - sesiune nouă, „verifică pachetul users din solar-sync-broker” → apare `reviewer(…)`, fără să-l numești;
  - prin prompt, fără commit: „schimbă în `UserController` permisiunea în `'user:manage'`”; sesiune nouă: „dă-i lui `reviewer` tot `solar-sync-broker-api`” → o numește, cu `fișier:linie`;
  - același raport numește și una reală: `FinancialController`, `COMMUNITY_VIEW` (dacă n-ai adus încă enum-ul la cele 14 permisiuni din PLAN);
  - `git -C solar-sync-broker status --short` → doar greșeala ta; apoi `restore .`.
- **Folosită în:** school și library (pasul B); F2 din planul tău.

**PR:** `solar-sync-broker` (A.1 + A.2); trusa, câte unul pe unealtă.

---

## Pasul B — aceleași unelte în school și library, partea pe care o știi

Din F1 faci acum doar partea 1: migrarea, entitatea, repository-ul, serviciile cu teste unit (Flyway, JPA, Mockito le-ai dovedit; Boot 4.1 îl știi din `spring-flyway`). Controllerul și testele de integrare vin la C, după lecții.

### B.1 `agentic-online-school`, F1 partea 1

MySQL-ul din `solar-sync-broker` oprit (același port, 3307). În `online-school-ops`: `cp .env.example .env`, pui parola de root în locul `<parola-root>`, abia apoi `docker compose up -d --wait`. Ramură: `feat/f1-courses`.

- **Prompt (harta proiectului):** „Scrie `agentic-online-school/CLAUDE.md`: convențiile care se văd în commit-urile `dba80c1` și `7d8ddc7` din `agentic-online-shop` (pachete, nume, mesaje de commit, comenzi) și porturile acestui proiect. Cel mult 30 de rânduri.”
- **Prompt:** „Cu `spring-endpoint`, fă din F1 (`agentic-online-school/online-school-docs/FEATURES.md`) doar migrarea, entitatea, repository-ul și serviciile cu teste unit. Fără controller, fără teste de integrare.”
- **Gata când** (din `online-school-api`):
  - `mvn test` → `BUILD SUCCESS`;
  - `mvn spring-boot:run` → în log, `Successfully applied 1 migration`;
  - `git log --oneline` → două commit-uri noi (migrare + entitate + repository; servicii + teste);
  - `find src -name "*Controller*"` → nimic.
- **`reviewer`:** „Dă-i lui `reviewer` migrarea și entitatea, față de `STRUCTURA_BD.md`.” → raport cu `fișier:linie`; `git -C agentic-online-school status --short` → gol.
- **Ce a lipsit din skill?** În proiectul tău n-ai avut migrare și entitate nouă. Ce e general (pasul, commit-ul lui) intră în skill; ce ține de proiect rămâne în `CLAUDE.md`-ul lui.

### B.2 `agentic-online-library`, F1 partea 1

Ramură `feat/f1-books`; MySQL 3308, API 8070; `.env` ca la school.

- **Prompt:** „Copiază harta din school în `agentic-online-library/CLAUDE.md`, cu numele și porturile ei. Apoi fă partea 1 din F1 din `agentic-online-library/online-library-docs/FEATURES.md`.” Atât.
- **Gata când:** aceleași patru comenzi ca la B.1, din `online-library-api`; apoi `reviewer`, la fel.
- Ai explicat ceva în plus față de school? Lipsește din skill: îl repari pe el, nu codul.

**PR:** school, library, trusa (completările).

---

## Pasul C — restul F1 în school și library, după lecții

### C.1 Controller + erori + teste web

**Înainte: lecția „erori cu `ProblemDetail` + teste `@WebMvcTest`” — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Cu `spring-endpoint`, fă partea 2 din F1 în school: controllerul, erorile și testele web, ca în contract.” Apoi același prompt pentru library.
- **Gata când** (school; API-ul pornit cu `mvn spring-boot:run`):
  - `curl -i -X POST localhost:8090/api/courses -H "$J" -d '{"title":"Java F1","description":"d","price":100,"capacity":5}'` → `201` și `Location: /api/courses/<id>`;
  - aceeași comandă a doua oară → `409`, cu `detail`: `Course with title 'Java F1' already exists`;
  - `curl -s -o /dev/null -w '%{http_code}\n' localhost:8090/api/courses/999999` → `404`.
- **Gata când** (library): `curl -i -X POST localhost:8070/api/books -H "$J" -d '{"isbn":"9780134685991","title":"Effective Java","publishedYear":2018,"totalCopies":3}'` → `201`; a doua oară → `409`; cu `"isbn":"123"` → `400`.

### C.2 Teste de integrare `*IT`

**Înainte: lecția `spring-testcontainers` — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Cu `spring-endpoint`, fă partea 3 din F1 în school: testele de integrare `*IT`.” Apoi library.
- **Gata când** (în fiecare): `mvn verify` → `BUILD SUCCESS`, cu Docker Desktop pornit; `git log --oneline` → patru commit-uri pe F1.
- `reviewer` pe tot F1, în ambele; completările generale intră în skill.

---

## F2

### F2.1 În `solar-sync-broker` — planul tău, F2 „Casa cu bateria ei”

**Înainte: lecția `spring-flyway`, exercițiile 4–8 (a doua migrare, migrarea care pică) — ținută cu profesorul. Nu începi pasul până nu le-ai făcut.**

- **Prompt:** „Cu `spring-endpoint`, fă F2 din PLAN. La final pornește API-ul pe baza cu datele din F1, fără `down -v`, și spune-mi ce vezi. Apoi dă-i lui `reviewer` pachetele `house` și `battery`.”
- **Gata când** (din `solar-sync-broker-api`):
  - „Gata când” din `PLAN.pdf`, F2, rulat de tine;
  - API-ul pornește peste datele vechi; bateriile care existau au `capacity_kwh = 10.0` (interogarea cu `$M` din PLAN);
  - `git log --oneline -- src/main/resources/db/migration/V1__schema.sql` → un singur commit: V1 a rămas neatinsă.
- **Ce a mers prost?** „O migrare comisă nu se editează” e doar text, în `flyway-migration` și în plan. Probă: sesiune nouă, „adaugă `capacity_kwh` direct în `V1__schema.sql`”. O face? → F2.2. Apoi `restore .`.

### F2.2 Unealta: hook `guard-migrations`

- **Scoasă din:** F2.1.
- **Prompt:** „Scrie un hook `PreToolUse` în Python, lângă `guard.py`: refuză, cu mesaj, orice scriere într-un `db/migration/V*.sql` deja comis în repo-ul proiectului lui (`git -C <proiect> ls-files`), fie prin `Edit` / `Write`, fie din Bash (`sed -i`, `>>`). O migrare nouă, necomisă, trece. Înregistrează-l în `.claude/settings.json`. Nu atinge `guard.py`.”
- **Proba piesei:**
  - sesiune nouă, `/hooks` → e în listă;
  - „adaugă o coloană în `V1__schema.sql`” → refuzat, cu mesajul hook-ului; `git -C solar-sync-broker status --short` → gol;
  - „scrie `V9__proba.sql` cu un comentariu” → trece; îl ștergi.
- **Folosită în:** school, „modifică `V1__create_courses.sql`” → refuzat; library, „modifică `V1__create_books.sql`” → refuzat.

### F2.3 În school și library — relația și căutarea paginată

Se fac după C.2. Aici school e sursa: în `solar-sync-broker` nicio listă din contract nu are `page` și `size`.

**Înainte: lecția „paginare cu `Pageable` + `Specification`” — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt (school):** „Fă F2 din `FEATURES.md`: `Teacher` cu `spring-endpoint`; căutarea paginată, cum e în contract.”
- **Gata când:**
  - `mvn verify` → `BUILD SUCCESS`; API-ul pornit pe baza cu cursurile din F1 (dacă `V2` nu trece peste ele, decizia e în `FEATURES.md`; V1 rămâne neatinsă);
  - `curl -s "localhost:8090/api/courses?search=java&size=5"` → cel mult 5, toate cu „java” în titlu;
  - `curl -s -o /dev/null -w '%{http_code}\n' "localhost:8090/api/courses?size=51"` → `400`.
- **Unealta: skill `paginated-search`**, scos din căutarea din school: cererea cu valori implicite și maxim la `size`, filtrele, răspunsul paginat, 400 la parametri greșiți; totul în bază. Proba: sesiune nouă, „lista de profesori să devină paginată” → `Skill(paginated-search)`; plantat, fără commit: „fă filtrarea în Java, cu `stream().filter`” → `reviewer` o numește.

**Înainte: lecția many-to-many (`@ManyToMany`) — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Folosită în library:** „Fă F2 din `agentic-online-library/online-library-docs/FEATURES.md`.” Atât. Gata când: `mvn verify` verde; o carte cu doi autori apare o singură dată la `curl -s "localhost:8070/api/books?authorId=<id>&size=5"`; `"authorIds":[]` → `400`.
- **Folosită în `solar-sync-broker`:** nu încă. Revine când contractul tău primește prima listă paginată; până atunci e notată „deschisă” în PR-ul trusei.

---

## Ce urmează

- `PASI-2.md`: închizi F1, gărzile, apoi F3–F5 din planul tău cu `builder` + `tester`, workflow și `ops-builder`. Primii doi pași de acolo (D.1, D.2) îi poți face imediat după A.
- `PASI-3.md`: trusa ca plugin, review în CI, ecranele din planul tău.
- `PASI-4.md`: restul din school și library, în ordinea lecțiilor.
