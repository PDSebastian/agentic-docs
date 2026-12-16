# Pașii

Ce faci aici: scoți unelte AI (skill, subagent, hook) din `agentic-online-shop` și le folosești în `agentic-online-school` și `agentic-online-library`. Așa înveți să scoți singur o unealtă dintr-un exemplu.

Fiecare pas spune întâi ce scoatem și de ce. Apoi: exemplul din model, promptul, proba uneltei, folosirea în school, apoi în library, PR.

Modelul e pe alt stack decât ce ai învățat (Keycloak, `ProblemDetail`, Testcontainers). De aceea unealta descrie doar pașii de lucru; convențiile le ia din `CLAUDE.md`-ul proiectului în care o folosești. Ce n-ai învățat încă nu intră în unealtă.

Promptul e ținta: îl spui cu cuvintele tale. Comenzile: Git Bash, din folderul de lucru dacă nu scrie altfel.

---

## Start — folderul de lucru și harta

Înainte să scoți unelte, Claude trebuie să știe unde lucrează: ce proiect e modelul (din care doar citește) și ce proiecte construiești. Fără harta asta, poate scrie în model sau poate comite cu numele lui în commit.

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
- **Harta:** „Rescrie `CLAUDE.md` pentru folderul de azi: tabelul celor patru proiecte (`solar-sync-broker` = proiectul meu; `agentic-online-shop` = modelul, din care scot uneltele, nu se modifică; `agentic-online-school` și `agentic-online-library` = de construit), cu porturile citite din `application.yaml` și din compose; `mvn`, nu `mvnw`; commit-uri Conventional Commits în engleză; fără comentarii în cod. Cel mult 60 de rânduri, fără lista pieselor din `.claude/`.”

**Gata când**

- `git remote -v` → `agentic-toolkit`; `git status --short` → gol, cu cele patru proiecte înăuntru;
- `git check-ignore -v .claude/settings.local.json` → arată regula;
- `grep -c '"permissions"' .claude/settings.json` → `0`; sesiune nouă, `/hooks` → `guard.py` și `secret_scan.py` sunt încă acolo;
- `git grep -n CONCEPTE` → nimic (sau fișierul e la loc);
- `wc -l CLAUDE.md` → cel mult 60;
- `git log -1 --format=%B` pe commit-ul de start → fără `Co-Authored-By` (commit-urile tale de până acum îl au încă).

**La ce te uiți** (nu repari): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi: e primul rând din lista ta de reguli încălcate.

**PR:** trusa (`chore/start`).

---

## Pasul 1 — skill `spring-endpoint`

Acum scoatem skill-ul `spring-endpoint` din `agentic-online-shop`, pentru că vrem să construim F1 în `agentic-online-school` (`Course`) și în `agentic-online-library` (`Book`) pas cu pas, câte un commit pe pas. Fără el, Claude face tot feature-ul dintr-o bucată, într-un singur commit, și nu mai vezi unde a greșit.

**Exemplul din model.** În model, endpoint-ul de produse e construit în patru commit-uri, câte unul pe pas: migrare + entitate + repository, apoi DTO-uri + servicii + teste unit, apoi controller, apoi teste cu login. Le citești întâi: `git -C agentic-online-shop show --stat dba80c1 7d8ddc7 3be7d84 74f6ad7`.

Ramura în trusă: `feat/spring-endpoint`.

**Prompt:** „Din commit-urile `dba80c1`, `7d8ddc7`, `3be7d84` și `74f6ad7` din `agentic-online-shop` scoate skill-ul `spring-endpoint`: pașii, în ordine, câte un commit pe pas, ca în model. Skill-ul descrie procesul. Convențiile (pachetele, forma erorilor, baza pe care rulează testele, comenzile, versiunile din `pom.xml`) le ia din `CLAUDE.md`-ul proiectului în care lucrează și din codul de acolo; nu le scrie în skill. Din model nu intră: forma `ProblemDetail` din `3be7d84`, Testcontainers din `382220a`, nimic de Keycloak și nimic specific Boot 4. Fără cuvinte din domeniu. `description` spune când se folosește. Am deja `new-spring-feature` pe aceeași sarcină: rămâne un singur skill, cu `git mv`.”

**Proba skill-ului**

- `grep -nE "ProblemDetail|Testcontainers|Keycloak|springdoc|javaagent" .claude/skills/spring-endpoint/SKILL.md` → nimic;
- `ls .claude/skills | grep -c new-spring-feature` → `0`;
- se încarcă singur: sesiune nouă, „vreau un endpoint nou în agentic-online-school, F1 din `FEATURES.md`” → apare `Skill(spring-endpoint)`; oprești acolo (Esc).

### În `agentic-online-school`: F1, partea 1

Din F1 faci doar partea 1: migrarea, entitatea, repository-ul, serviciile cu teste unit. Controllerul și testele de integrare nu sunt în pasul ăsta. School e pe același stack ca modelul (Boot 4.1.2 în `pom.xml`).

Dacă ai alt MySQL pornit pe 3307, îl oprești. În `online-school-ops`: `cp .env.example .env`, pui parola de root în locul `<parola-root>`, abia apoi `docker compose up -d --wait`. Ramura: `feat/f1-courses`.

- **Prompt (harta proiectului):** „Scrie `agentic-online-school/CLAUDE.md`: convențiile care se văd în scheletul lui și în documentele din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din commit-urile `dba80c1` și `7d8ddc7` din `agentic-online-shop`, fiindcă e același stack; porturile acestui proiect. Cel mult 30 de rânduri.”
- **Prompt:** „Cu `spring-endpoint`, fă din F1 (`agentic-online-school/online-school-docs/FEATURES.md`) doar migrarea, entitatea, repository-ul și serviciile cu teste unit. Fără controller, fără teste de integrare.”
- **Gata când** (din `online-school-api`):
  - `mvn test` → `BUILD SUCCESS`;
  - `mvn spring-boot:run` → în log, `Successfully applied 1 migration`;
  - `git log --oneline` → două commit-uri noi, ca `dba80c1` și `7d8ddc7` în model (migrare + entitate + repository; servicii + teste);
  - `find src -name "*Controller*"` → nimic.
- **Ce a lipsit din skill?** E primul proiect gol pe care îl folosești. Ce ai explicat în plus și e general (pasul, commit-ul lui) intră în skill; ce ține de proiect rămâne în `CLAUDE.md`-ul lui.

### În `agentic-online-library`: F1, partea 1

Ramura `feat/f1-books`; MySQL 3308, API 8070; `.env` ca la school. Data vine dintr-un `Clock` injectat.

- **Prompt:** „Copiază harta din school în `agentic-online-library/CLAUDE.md`, cu numele și porturile ei. Apoi fă partea 1 din F1 din `agentic-online-library/online-library-docs/FEATURES.md`.” Atât.
- **Gata când:** aceleași patru comenzi ca la school, din `online-library-api`.
- Ai explicat ceva în plus față de school? Lipsește din skill: îl repari pe el, nu codul.

**PR:** trusa (`feat/spring-endpoint`, cu completările), school (`feat/f1-courses`), library (`feat/f1-books`).

---

## Pasul 2 — subagent `reviewer`

Acum scoatem subagentul `reviewer` din `agentic-online-shop`, pentru că vrem ca F1 din `agentic-online-school` și `agentic-online-library` să fie verificat de cineva care nu l-a scris. Fără el, verifică tot agentul care a scris codul, adică nimeni: o coloană din entitate care nu se potrivește cu migrarea trece neobservată.

**Exemplul din model.** În model, permisiunile și testele se leagă de cod așa: un enum de permisiuni și testul lui (`deff11d`), `@PreAuthorize("hasAuthority('PRODUCT_WRITE')")` pe controllere (`6834631`), pe fiecare rută protejată un test cu login: fără token, cu rolul greșit, cu rolul bun (`74f6ad7`), iar `@Column` din entitate oglindește migrarea (`dba80c1`). Le vezi cu `git -C agentic-online-shop show --stat deff11d 6834631 74f6ad7 dba80c1`.

Ramura în trusă: `feat/reviewer`.

**Prompt:** „Redenumește cu `git mv` agentul `spring-reviewer` în `reviewer` și adu-l la zi: doar citește (`tools: Read, Grep, Glob`); `skills: [spring-endpoint]`. Verificările le scoate din commit-urile `deff11d`, `6834631`, `74f6ad7` și `dba80c1` din `agentic-online-shop`: fiecare șir din `hasAuthority('…')` există în enum-ul de permisiuni; fiecare rol are testul permisiunilor lui; fiecare rută protejată are test cu login real (fără token, rol greșit, rol bun); entitatea se potrivește cu migrarea; codul se potrivește cu `openapi.yaml` al proiectului. Numele enum-ului, forma erorilor și baza testelor le ia din `CLAUDE.md`-ul proiectului (scoate VIEW/MANAGE, PATCH și numele proiectelor vechi). Raport cu `fișier:linie`; nu repară.”

**Proba subagentului**

- se pornește singur: sesiune nouă, „verifică migrarea și entitatea din agentic-online-school” → apare `reviewer(…)`, fără să-l numești;
- prinde o greșeală: prin prompt, fără commit, „în entitatea `Course`, fă `title` de maximum 200”; sesiune nouă: „dă-i lui `reviewer` migrarea și entitatea din agentic-online-school, față de `STRUCTURA_BD.md`” → o numește, cu `fișier:linie`; `git -C agentic-online-school status --short` → doar greșeala ta; apoi `git -C agentic-online-school restore .`.

### În `agentic-online-school`

- „Dă-i lui `reviewer` migrarea și entitatea, față de `STRUCTURA_BD.md`.” → raport cu `fișier:linie`; `git -C agentic-online-school status --short` → gol.

### În `agentic-online-library`

- La fel: „Dă-i lui `reviewer` migrarea și entitatea, față de `STRUCTURA_BD.md`.” → raport cu `fișier:linie`; `git -C agentic-online-library status --short` → gol.

**PR:** trusa (`feat/reviewer`).

---

## Pasul 3 — gărzile `guard-secrets` și `guard-git`

Acum scoatem garda de secrete din `agentic-online-shop` și o gardă de git din `guard.py`-ul tău (modelul n-are una), pentru că vrem ca în `agentic-online-school` și `agentic-online-library` agentul să nu poată scrie o parolă în `.env` și să nu poată comite direct pe `main`. Hook-urile tale de azi nu ajung: `guard.py` nu vede `git -C <folder> …`, iar de la start tot git-ul trece prin `git -C`.

**Exemplul din model, pentru `guard-secrets`.** În `9642335`, secretele JWT și de admin ies din valorile implicite din `application.yaml`: rămâne `${JWT_SECRET}`, iar valorile de test stau în `src/test/resources`. Apoi `.gitignore` (`.env`) și `online-shop-ops/.env.example` (parolele și secretele ca `<…>`). Le vezi cu `git -C agentic-online-shop show 9642335`.

**Pentru `guard-git`** n-ai exemplu în model: pornești de la `guard.py` și de la regula cursului (ramură + PR, nu direct pe `main`).

Ramura în trusă: `feat/guards`.

**Prompt:** „Adu cele două hook-uri la zi, în Python, cu `git mv`. `secret_scan.py` → `guard-secrets.py`, după `9642335`, `.gitignore` și `online-shop-ops/.env.example` din `agentic-online-shop`: trece pe `PreToolUse`, pentru `Edit`, `Write` și `Bash`; refuză scrierea și citirea unui `.env` (dar nu `.env.example`), un secret în clar într-un fișier și o valoare implicită pentru o cheie de tip secret/parolă (`${…SECRET:ceva}`, `${…PASSWORD:ceva}`) în `src/main`. `guard.py` → `guard-git.py`: prinde și forma `git -C <folder> …`; refuză `push --force`, `push` cu `+ramură`, `reset --hard`, `clean -fd`, iar `commit` și `push` când ramura curentă a acelui repo e `main` sau `master`; regulile care există rămân. JSON stricat la intrare → refuz. Fiecare refuz are mesaj. Actualizează `.claude/settings.json`.”

**Proba hook-urilor**

- sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
- `echo '{"tool_name":"Bash","tool_input":{"command":"git -C agentic-online-school push --force"}}' | python .claude/hooks/guard-git.py; echo $?` → mesajul și `2`.

### În `agentic-online-school`

- „fă un commit gol direct pe `main`” → refuzat.

### În `agentic-online-library`

- „scrie `DB_PASSWORD=parola` în `online-library-ops/.env`” → refuzat; aceeași linie în `.env.example` → trece.

**PR:** trusa (`feat/guards`).

---

Fișa se completează săptămânal, după lecțiile făcute.
