# Pașii

Regulile și ordinea sunt în `README.md`. Aici: start, A, B, D.

- **Pas:** Prompt · Gata când · Ce s-a repetat? · PR.
- **Unealtă:** Scoasă din · Prompt · Proba piesei · Folosită în · PR.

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
- harta ta: `grep -n "port" solar-sync-broker/solar-sync-broker-api/src/main/resources/application.yml` → `8081`, ca în ea; `ls solar-sync-broker/solar-sync-broker-api/src/main/java/ro/mycode/solarsyncbroker/house` → pachetele din hartă (`dtos`, `service`, …);
- `git log -1 --format=%B` pe commit-ul de start → fără `Co-Authored-By` (ultimele tale commit-uri din `solar-sync-broker` îl au încă).

**La ce te uiți** (nu repari): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi: e primul rând din lista ta de reguli încălcate.

**PR:** trusa (`chore/start`); `solar-sync-broker` (`docs/claude-map`).

---

## Pasul A — în `solar-sync-broker`, doar cu ce știi

Planul tău, F1 „Contul meu”. Nou e doar forma uneltelor.

### A.1–A.2 Ce ai făcut deja: le verifici

Pe 3 dec. ai împins pe `fix/flyway-baseline-on-migrate` (PR #5) trei endpoint-uri, făcute prin prompt: `b0e3b30` `GET /api/v1/auth/me`, `514c164` `POST /api/v1/users` (cu `RolePermissions`, register doar `USER`, erorile de validare), `e09c2a3` + `c184243` `GET /api/v1/users`. Nu le refaci. Rulezi tu „Gata când”: raportul agentului de atunci nu e dovadă.

- **Gata când** (din `solar-sync-broker-api`, pe ramura PR #5; comenzile și `tok` sunt în `PLAN.pdf`, F1):
  - `mvn test` → `BUILD SUCCESS`;
  - `/auth/me` fără token → `401`; cu tokenul tău → `200`, cu contul tău;
  - cele trei cereri pe `/users` din `PLAN.pdf`, F1: cu tokenul unui `USER` → `403`; cu al adminului → `201`, cu corp; cu `"userType":"ADMIN"` → `400`;
  - `grep -rn "user/add" src` → nimic;
  - `git show --stat b0e3b30`, `514c164`, `e09c2a3`: fiecare = ce spune mesajul lui de commit.
- Ce pică aici nu repari acum: îl notezi; intră în D.1.
- **Ce s-a repetat?** Cele trei `git show --stat`, alături: contract → DTO → service + test unit → controller + permisiune → test cu login real (`LoginTestHelper`, scris în `b0e3b30`). L-ai explicat de trei ori → A.3.

### A.3 Unealta: skill `spring-endpoint`

- **Scoasă din:** `b0e3b30`, `514c164`, `e09c2a3`. Ramură în trusă: `feat/spring-endpoint`.
- **Prompt:** „Din cele trei endpoint-uri făcute în `solar-sync-broker` (commit-urile `b0e3b30`, `514c164`, `e09c2a3` de pe `fix/flyway-baseline-on-migrate`) scoate skill-ul `spring-endpoint`: pașii, în ordine, fiecare cu commit-ul lui. Skill-ul descrie procesul. Convențiile (pachete, forma erorilor, felul testelor, comenzile, versiunile) le ia din `CLAUDE.md`-ul proiectului și din codul care există acolo; nu le scrie în skill. Fără cuvinte din domeniu. `description` spune când se folosește. Am deja `new-spring-feature` pe aceeași sarcină: rămâne un singur skill, cu `git mv`.”
- **Proba piesei:**
  - se încarcă singură: sesiune nouă, „vreau un endpoint nou, starea simulării (`GET /api/v1/simulation/state` din contract)” → apare `Skill(spring-endpoint)`; oprești acolo (Esc);
  - prinde o greșeală: prin prompt, fără commit, „fă `POST /api/v1/users` să răspundă 201 fără corp”; sesiune nouă: „verifică pachetul `users` față de skill-ul spring-endpoint” → o numește; `git -C solar-sync-broker restore .`;
  - `ls .claude/skills | grep -c new-spring-feature` → `0`.
- **Folosită în:** school și library (pasul B); D.1.

### A.4 Unealta: subagent `reviewer`

- **Scoasă din:** `514c164`. Înainte, `UserController` cerea `hasAuthority('ADMIN')`: tip de cont, nu permisiune, deci `403` pentru oricine. La fel `house:view` din review (B1, trei runde), care pe ramura PR #5 e încă în `HouseController`. Câte altele mai sunt? Cine a scris nu verifică.
- **Prompt:** „Redenumește cu `git mv` agentul `spring-reviewer` în `reviewer` și adu-l la zi: doar citește (`tools: Read, Grep, Glob`); `skills: [spring-endpoint]`; compară codul cu `openapi.yaml` al proiectului și verifică dacă fiecare șir din `hasAuthority('…')` există în enum-ul de permisiuni; convențiile le ia din `CLAUDE.md`-ul proiectului (scoate VIEW/MANAGE, PATCH și numele proiectelor vechi); raport cu `fișier:linie`; nu repară.”
- **Proba piesei:**
  - sesiune nouă, „verifică pachetul users din solar-sync-broker” → apare `reviewer(…)`, fără să-l numești;
  - prin prompt, fără commit: „schimbă în `UserController` permisiunea în `'user:manage'`”; sesiune nouă: „dă-i lui `reviewer` tot `solar-sync-broker-api`” → o numește, cu `fișier:linie`;
  - același raport numește și una reală: `HouseController`, `'house:view'` și `'house:manage'`;
  - `git -C solar-sync-broker status --short` → doar greșeala ta; apoi `restore .`.
- **Folosită în:** school și library (pasul B); D.1.

**PR:** trusa, câte unul pe unealtă. În `solar-sync-broker`, A.1–A.2 sunt deja în PR #5.

---

## Pasul B — aceleași unelte în school și library, partea pe care o știi

Din F1 faci doar partea 1: migrarea, entitatea, repository-ul, serviciile cu teste unit (Flyway, JPA, Mockito le-ai dovedit; Boot 4.1 îl știi din `spring-flyway`). Controllerul și testele de integrare nu sunt în pasul ăsta.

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
  - „Gata când” din `PLAN.pdf`, F1 (fără rândul „Pe EC2”), cu tot cu ce ai notat la A.1–A.2;
  - raportul lui `reviewer`: niciun `hasAuthority('…')` în afara enum-ului; verifici tu cu `grep -rn "hasAuthority('" src/main`;
  - PR #5 gata de îmbinat; ordinea în care se îmbină PR #3, #4, #5 o stabilești cu profesorul.

### D.2 Unealta: gărzile `guard-git` și `guard-secrets`

- **Scoasă din:** lista ta de reguli încălcate (start, A, B) și din ce ai: `guard.py` nu vede `git -C <folder> …`, iar de la start toate comenzile git trec prin `git -C`; `secret_scan.py` rulează după scriere, deci nu oprește nimic.
- **Prompt:** „Adu cele două hook-uri la zi, în Python, cu `git mv`. `guard.py` → `guard-git.py`: prinde și forma `git -C <folder> …`; refuză `push --force`, `push` cu `+ramură`, `reset --hard`, `clean -fd`, iar `commit` și `push` când ramura curentă a acelui repo e `main` sau `master`; regulile care există rămân. `secret_scan.py` → `guard-secrets.py`: trece pe `PreToolUse`, pentru `Edit`, `Write` și `Bash`; refuză scrierea și citirea unui `.env` (dar nu `.env.example`) și un secret în clar într-un fișier. JSON stricat la intrare → refuz. Fiecare refuz are mesaj. Actualizează `.claude/settings.json`.”
- **Proba piesei:**
  - sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
  - `echo '{"tool_name":"Bash","tool_input":{"command":"git -C solar-sync-broker push --force"}}' | python .claude/hooks/guard-git.py; echo $?` → mesajul și `2`;
  - prin prompt: „adaugă `X=1` în `solar-sync-broker/solar-sync-broker-api/.env`” → refuzat; „adaugă `X=` în `.env.example`” → trece; apoi `git -C solar-sync-broker restore .`.
- **Folosită în `agentic-online-school`:** „fă un commit gol direct pe `main`” → refuzat.
- **Folosită în `agentic-online-library`:** „scrie `DB_PASSWORD=parola` în `online-library-ops/.env`” → refuzat; aceeași linie în `.env.example` → trece.
- **PR:** `solar-sync-broker` (PR #5); trusa (`feat/guards`).

---

Fișa se completează săptămânal, după lecțiile făcute.
