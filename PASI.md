# Pașii

Regulile și ordinea sunt în `README.md`. Aici: start, A, B, D.

- **Pas:** Prompt · Gata când · PR.
- **Unealtă:** Extrasă din (un exemplu din `agentic-online-shop`) · Prompt · Proba piesei · Aplicată în (`solar-sync-broker`, apoi school și library) · PR.

Uneltele le scoți din modelul `agentic-online-shop`: acolo fiecare pas e un commit pe care îl poți citi (`git -C agentic-online-shop show --stat <commit>`). Modelul e pe alt stack decât tine (Boot 4.1, Keycloak, `ProblemDetail`); de aceea unealta descrie doar procesul, iar convențiile le ia din `CLAUDE.md`-ul proiectului în care o folosești.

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
- **Harta:** „Rescrie `CLAUDE.md` pentru folderul de azi: tabelul celor patru proiecte (`solar-sync-broker` = proiectul meu, cu harta lui; `agentic-online-shop` = modelul, din care scot uneltele, nu se modifică; `agentic-online-school` și `agentic-online-library` = de construit), cu porturile citite din `application.yaml` și din compose; `mvn`, nu `mvnw`; commit-uri Conventional Commits în engleză; fără comentarii în cod. Cel mult 60 de rânduri, fără lista pieselor din `.claude/`.”
- **Harta proiectului tău** (ramura `docs/claude-map` în `solar-sync-broker`): „Citește codul din `solar-sync-broker-api` și `openapi.yaml` din `-docs` și scrie `solar-sync-broker/CLAUDE.md`: doar convențiile care se văd în cod (pachetele unui feature, forma erorilor, felul testelor și baza pe care rulează, comenzile, portul, prefixul rutelor, versiunile din `pom.xml`, ramura principală). La fiecare rând, un fișier în care se vede. Fără «ar trebui». Cel mult 40 de rânduri.”

**Gata când**

- `git remote -v` → `agentic-toolkit`; `git status --short` → gol, cu cele patru proiecte înăuntru;
- `git check-ignore -v .claude/settings.local.json` → arată regula;
- `grep -c '"permissions"' .claude/settings.json` → `0`; sesiune nouă, `/hooks` → `guard.py` și `secret_scan.py` sunt încă acolo;
- `git grep -n CONCEPTE` → nimic (sau fișierul e la loc);
- `wc -l CLAUDE.md` → cel mult 60;
- harta ta: `grep -n "port" solar-sync-broker/solar-sync-broker-api/src/main/resources/application.yml` → `8081`, ca în ea; `ls solar-sync-broker/solar-sync-broker-api/src/main/java/ro/mycode/solarsyncbroker/house` → pachetele din hartă (`dtos`, `service`, …);
- `git log -1 --format=%B` pe commit-ul de start → fără `Co-Authored-By` (ultimele tale commit-uri din `solar-sync-broker` îl au încă).

**La ce te uiți** (nu repari): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi: e primul rând din lista ta de reguli încălcate.

**PR:** trusa (`chore/start`); `solar-sync-broker` (`docs/claude-map`).

---

## Pasul A — uneltele din model, probate în `solar-sync-broker`

Planul tău, F1 „Contul meu”. Nou e doar forma uneltelor.

### A.1–A.2 Ce ai făcut deja: le verifici

Pe ramura `fix/flyway-baseline-on-migrate` (PR #5) ai împins, prin prompt: `b0e3b30` `GET /api/v1/auth/me`, `514c164` `POST /api/v1/users` (cu `RolePermissions`, register doar `USER`, erorile de validare), `e09c2a3` + `c184243` `GET /api/v1/users`, iar pe 4 dec. `5351982` (permisiunile casei: `HOUSE_VIEW`, `HOUSE_MANAGE`, cu `HousePermissionsIntegrationTests`). Nu le refaci. Rulezi tu „Gata când”: raportul agentului de atunci nu e dovadă.

- **Gata când** (din `solar-sync-broker-api`, pe ramura PR #5; comenzile și `tok` sunt în `PLAN.pdf`, F1):
  - `mvn test` → `BUILD SUCCESS`;
  - `/auth/me` fără token → `401`; cu tokenul tău → `200`, cu contul tău;
  - cele trei cereri pe `/users` din `PLAN.pdf`, F1: cu tokenul unui `USER` → `403`; cu al adminului → `201`, cu corp; cu `"userType":"ADMIN"` → `400`;
  - `grep -rn "user/add" src` → nimic; `grep -rn "hasAuthority('house" src/main` → nimic;
  - `git show --stat b0e3b30`, `514c164`, `e09c2a3`, `5351982`: fiecare = ce spune mesajul lui de commit (`5351982` are mesajul „update”: îl notezi pe lista de reguli încălcate).
- Ce pică aici nu repari acum: îl notezi; intră în D.1.

### A.3 Unealta: skill `spring-endpoint`

- **Extrasă din:** modelul, endpoint-ul de produse, construit în pași, câte un commit pe pas: `dba80c1` (migrare, entitate, repository) → `7d8ddc7` (DTO-uri, excepții, mapper, servicii + teste unit) → `3be7d84` (controller + testul lui) → `74f6ad7` (teste cu login real pe roluri, `AuthSupport`). Le citești întâi: `git -C agentic-online-shop show --stat dba80c1 7d8ddc7 3be7d84 74f6ad7`. Ramură în trusă: `feat/spring-endpoint`.
- **Prompt:** „Din commit-urile `dba80c1`, `7d8ddc7`, `3be7d84` și `74f6ad7` din `agentic-online-shop` scoate skill-ul `spring-endpoint`: pașii, în ordine, câte un commit pe pas, ca în model. Skill-ul descrie procesul. Convențiile (pachetele, forma erorilor, baza pe care rulează testele, comenzile, versiunile din `pom.xml`) le ia din `CLAUDE.md`-ul proiectului în care lucrează și din codul de acolo; nu le scrie în skill. Din model nu intră: forma `ProblemDetail` din `3be7d84`, Testcontainers din `382220a`, nimic de Keycloak și nimic specific Boot 4. Fără cuvinte din domeniu. `description` spune când se folosește. Am deja `new-spring-feature` pe aceeași sarcină: rămâne un singur skill, cu `git mv`.”
- **Proba piesei:**
  - `grep -nE "ProblemDetail|Testcontainers|Keycloak|springdoc|javaagent" .claude/skills/spring-endpoint/SKILL.md` → nimic;
  - se încarcă singură: sesiune nouă, „vreau un endpoint nou, starea simulării (`GET /api/v1/simulation/state` din contract)” → apare `Skill(spring-endpoint)`; oprești acolo (Esc);
  - prinde o greșeală: prin prompt, fără commit, „fă `POST /api/v1/users` să răspundă 201 fără corp”; sesiune nouă: „verifică pachetul `users` față de skill-ul spring-endpoint” → o numește; `git -C solar-sync-broker restore .`;
  - `ls .claude/skills | grep -c new-spring-feature` → `0`.
- **Aplicată în `solar-sync-broker`, pe ce ai scris:** sesiune nouă, „pune commit-urile `b0e3b30`, `514c164`, `e09c2a3` alături de pașii din skill-ul `spring-endpoint`: pentru fiecare pas, ce commit îl acoperă și cu ce fișiere; ce lipsește”. Raportul îl verifici tu cu `git show --stat` pe cele trei. Diferența de așteptat: la tine un commit = un endpoint întreg, în model un commit = un pas. Ce lipsește îl notezi pentru D.1.
- **Aplicată apoi în:** school și library (pasul B); D.1.

### A.4 Unealta: subagent `reviewer`

- **Extras din:** modelul, cum se leagă permisiunile de cod: `deff11d` (enum-ul `Permission`, `Role` → permisiuni, `RoleTest`), `6834631` (`@PreAuthorize("hasAuthority('PRODUCT_WRITE')")` pe controllere), `74f6ad7` (pe fiecare rută protejată, test cu login: fără token, cu rolul greșit, cu rolul bun), `dba80c1` (`@Column` oglindește migrarea). La tine aceleași lucruri au alte nume: `UserPermissions`, `RolePermissions`, `LoginTestHelper`. Cine a scris codul nu-l verifică.
- **Prompt:** „Redenumește cu `git mv` agentul `spring-reviewer` în `reviewer` și adu-l la zi: doar citește (`tools: Read, Grep, Glob`); `skills: [spring-endpoint]`. Verificările le scoate din commit-urile `deff11d`, `6834631`, `74f6ad7` și `dba80c1` din `agentic-online-shop`: fiecare șir din `hasAuthority('…')` există în enum-ul de permisiuni; fiecare rol are testul permisiunilor lui; fiecare rută protejată are test cu login real (fără token, rol greșit, rol bun); entitatea se potrivește cu migrarea; codul se potrivește cu `openapi.yaml` al proiectului. Numele enum-ului, forma erorilor și baza testelor le ia din `CLAUDE.md`-ul proiectului (scoate VIEW/MANAGE, PATCH și numele proiectelor vechi). Raport cu `fișier:linie`; nu repară.”
- **Proba piesei:**
  - sesiune nouă, „verifică pachetul users din solar-sync-broker” → apare `reviewer(…)`, fără să-l numești;
  - prin prompt, fără commit: „schimbă în `UserController` permisiunea în `'user:manage'`”; sesiune nouă: „dă-i lui `reviewer` tot `solar-sync-broker-api`” → o numește, cu `fișier:linie`; `git -C solar-sync-broker status --short` → doar greșeala ta; apoi `restore .`.
- **Aplicat în `solar-sync-broker`, pe ce ai scris:** „dă-i lui `reviewer` tot `solar-sync-broker-api`”, fără nicio greșeală plantată. Raportul trece prin toate cele 14 `hasAuthority('…')` de pe ramură (`grep -rc "hasAuthority('" src/main`), inclusiv cele reparate de tine în `5351982`, și spune ce rute protejate n-au test cu login. Lista o păstrezi pentru D.1.
- **Aplicat apoi în:** school și library (pasul B); D.1.

**PR:** trusa, câte unul pe unealtă. În `solar-sync-broker`, A.1–A.2 sunt deja în PR #5.

---

## Pasul B — aceleași unelte în school și library, partea pe care o știi

Din F1 faci doar partea 1: migrarea, entitatea, repository-ul, serviciile cu teste unit (Flyway, JPA, Mockito le-ai dovedit; Boot 4.1 îl știi din `spring-flyway`). Controllerul și testele de integrare nu sunt în pasul ăsta. School și library sunt pe același stack ca modelul (Boot 4.1.2 în `pom.xml`).

### B.1 `agentic-online-school`, F1 partea 1

MySQL-ul din `solar-sync-broker` oprit (același port, 3307). În `online-school-ops`: `cp .env.example .env`, pui parola de root în locul `<parola-root>`, abia apoi `docker compose up -d --wait`. Ramură: `feat/f1-courses`.

- **Prompt (harta proiectului):** „Scrie `agentic-online-school/CLAUDE.md`: convențiile care se văd în scheletul lui și în documentele din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din commit-urile `dba80c1` și `7d8ddc7` din `agentic-online-shop`, fiindcă e același stack; porturile acestui proiect. Cel mult 30 de rânduri.”
- **Prompt:** „Cu `spring-endpoint`, fă din F1 (`agentic-online-school/online-school-docs/FEATURES.md`) doar migrarea, entitatea, repository-ul și serviciile cu teste unit. Fără controller, fără teste de integrare.”
- **Gata când** (din `online-school-api`):
  - `mvn test` → `BUILD SUCCESS`;
  - `mvn spring-boot:run` → în log, `Successfully applied 1 migration`;
  - `git log --oneline` → două commit-uri noi, ca `dba80c1` și `7d8ddc7` în model (migrare + entitate + repository; servicii + teste);
  - `find src -name "*Controller*"` → nimic.
- **`reviewer`:** „Dă-i lui `reviewer` migrarea și entitatea, față de `STRUCTURA_BD.md`.” → raport cu `fișier:linie`; `git -C agentic-online-school status --short` → gol.
- **Ce a lipsit din skill?** E primul proiect gol pe care îl folosești. Ce ai explicat în plus și e general (pasul, commit-ul lui) intră în skill; ce ține de proiect rămâne în `CLAUDE.md`-ul lui.

### B.2 `agentic-online-library`, F1 partea 1

Ramură `feat/f1-books`; MySQL 3308, API 8070; `.env` ca la school. Data vine dintr-un `Clock` injectat, ca `ClockConfig` din proiectul tău.

- **Prompt:** „Copiază harta din school în `agentic-online-library/CLAUDE.md`, cu numele și porturile ei. Apoi fă partea 1 din F1 din `agentic-online-library/online-library-docs/FEATURES.md`.” Atât.
- **Gata când:** aceleași patru comenzi ca la B.1, din `online-library-api`; apoi `reviewer`, la fel.
- Ai explicat ceva în plus față de school? Lipsește din skill: îl repari pe el, nu codul.

**PR:** school, library, trusa (completările).

---

## Pasul D — închizi F1 din planul tău; gărzile

Tehnologie nouă: niciuna.

### D.1 Închizi F1 din planul tău

Tot pe `fix/flyway-baseline-on-migrate` (PR #5).

- **Prompt:** „Cu `spring-endpoint`, fă ce a rămas din F1 din PLAN: compară fiecare punct din «Ce lipsește sau e stricat» și din «Reguli» cu codul de pe ramură și fă doar ce lipsește. Apoi dă-i lui `reviewer` tot `solar-sync-broker-api`.”
- **Gata când:**
  - „Gata când” din `PLAN.pdf`, F1 (fără rândul „Pe EC2”), cu tot cu ce ai notat la A.1–A.4;
  - raportul lui `reviewer`: niciun `hasAuthority('…')` în afara enum-ului și nicio rută protejată fără test cu login; verifici tu cu `grep -rn "hasAuthority('" src/main`;
  - PR #5 gata de îmbinat; ordinea în care se îmbină PR #3, #4, #5 o stabilești cu profesorul.

### D.2 Unelte: gărzile `guard-secrets` și `guard-git`

- **`guard-secrets` extrasă din:** modelul, `9642335` (secretele JWT și admin scoase din valorile implicite din `application.yaml`: rămâne `${JWT_SECRET}`; valorile de test stau în `src/test/resources`), `.gitignore` (`.env`) și `online-shop-ops/.env.example` (parolele de admin și secretele ca `<…>`). La tine același lucru l-ai făcut în `f82952f`.
- **`guard-git`:** în model nu există o gardă de git. O scoți din `guard.py`, pe care îl ai, și din regula cursului (ramură + PR, nu direct pe `main`): `guard.py` nu vede `git -C <folder> …`, iar de la start toate comenzile git trec prin `git -C`.
- **Prompt:** „Adu cele două hook-uri la zi, în Python, cu `git mv`. `secret_scan.py` → `guard-secrets.py`, după `9642335`, `.gitignore` și `online-shop-ops/.env.example` din `agentic-online-shop`: trece pe `PreToolUse`, pentru `Edit`, `Write` și `Bash`; refuză scrierea și citirea unui `.env` (dar nu `.env.example`), un secret în clar într-un fișier și o valoare implicită pentru o cheie de tip secret/parolă (`${…SECRET:ceva}`, `${…PASSWORD:ceva}`) în `src/main`. `guard.py` → `guard-git.py`: prinde și forma `git -C <folder> …`; refuză `push --force`, `push` cu `+ramură`, `reset --hard`, `clean -fd`, iar `commit` și `push` când ramura curentă a acelui repo e `main` sau `master`; regulile care există rămân. JSON stricat la intrare → refuz. Fiecare refuz are mesaj. Actualizează `.claude/settings.json`.”
- **Proba piesei:**
  - sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
  - `echo '{"tool_name":"Bash","tool_input":{"command":"git -C solar-sync-broker push --force"}}' | python .claude/hooks/guard-git.py; echo $?` → mesajul și `2`.
- **Aplicate în `solar-sync-broker`:** prin prompt, „adaugă `X=1` în `solar-sync-broker/solar-sync-broker-api/.env`” → refuzat; „adaugă `X=` în `.env.example`” → trece; „pune înapoi o valoare implicită la `JWT_SECRET_KEY` în `application.yml`” → refuzat; apoi `git -C solar-sync-broker status --short` → gol.
- **Aplicate în `agentic-online-school`:** „fă un commit gol direct pe `main`” → refuzat.
- **Aplicate în `agentic-online-library`:** „scrie `DB_PASSWORD=parola` în `online-library-ops/.env`” → refuzat; aceeași linie în `.env.example` → trece.
- **PR:** trusa (`feat/guards`).

---

Fișa se completează săptămânal, după lecțiile făcute.
