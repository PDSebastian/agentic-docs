# Pașii 2 — agenții scriu, tu orchestrezi

Continuă `PASI.md`. Totul e în `solar-sync-broker`, pe planul tău F1–F5, doar cu ce știi. Aceeași formă: pas (Prompt · Gata când · Ce s-a repetat? · PR) și unealtă (Scoasă din · Prompt · Proba piesei · Folosită în · PR).

Ținta fișei: la final, sesiunea ta principală dă un feature unui workflow și verifică. Nu mai scrie cod.

„Gata când” din `PLAN.pdf` = toate comenzile de la feature-ul acela, rulate de tine din `solar-sync-broker-api`.

| Pas | Ce | Unealta | Poți acum? |
|---|---|---|---|
| D.1 | închizi F1 din plan | — | da |
| D.2 | gărzile | hook-uri `guard-git`, `guard-secrets` | da |
| E | F3 „Poarta” | subagenți `builder`, `tester` | după F2.1 din `PASI.md` |
| G | F4, apoi F5 | workflow `feature-az` | după E |
| H | livrarea F1–F5 | subagent `ops-builder` | după G |
| L | F6, F7, F8 | — | după lecții (la sfârșit) |

---

## D.1 Închizi F1 din planul tău

După pasul A. Tehnologie nouă: niciuna.

- **Prompt:** „Cu `spring-endpoint`, fă ce a rămas din F1 din PLAN: harta de permisiuni pe tip de cont, erorile de validare ca 400 cu corp, regulile de la register. Apoi dă-i lui `reviewer` tot `solar-sync-broker-api`.”
- **Gata când:**
  - „Gata când” din `PLAN.pdf`, F1 (fără rândul „Pe EC2”: vine la H);
  - raportul lui `reviewer`: niciun `hasAuthority('…')` în afara enum-ului; verifici tu cu `grep -rn "hasAuthority('" src/main`;
  - PR îmbinat în `master`.

## D.2 Unealta: gărzile `guard-git` și `guard-secrets`

- **Scoasă din:** lista ta de reguli încălcate (start, A, B) și din ce ai: `guard.py` nu vede `git -C <folder> …`, iar de la start toate comenzile git trec prin `git -C`; `secret_scan.py` rulează după scriere, deci nu oprește nimic.
- **Prompt:** „Adu cele două hook-uri la zi, în Python, cu `git mv`. `guard.py` → `guard-git.py`: prinde și forma `git -C <folder> …`; refuză `push --force`, `push` cu `+ramură`, `reset --hard`, `clean -fd`, iar `commit` și `push` când ramura curentă a acelui repo e `main` sau `master`; regulile care există rămân. `secret_scan.py` → `guard-secrets.py`: trece pe `PreToolUse`, pentru `Edit`, `Write` și `Bash`; refuză scrierea și citirea unui `.env` (dar nu `.env.example`) și un secret în clar într-un fișier. JSON stricat la intrare → refuz. Fiecare refuz are mesaj. Actualizează `.claude/settings.json`.”
- **Proba piesei:**
  - sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
  - `echo '{"tool_name":"Bash","tool_input":{"command":"git -C solar-sync-broker push --force"}}' | python .claude/hooks/guard-git.py; echo $?` → mesajul și `2`;
  - prin prompt: „adaugă `X=1` în `solar-sync-broker/solar-sync-broker-api/.env`” → refuzat; „adaugă `X=` în `.env.example`” → trece; apoi `git -C solar-sync-broker restore .`.
- **Folosită în `agentic-online-school`:** „fă un commit gol direct pe `main`” → refuzat.
- **Folosită în `agentic-online-library`:** „scrie `DB_PASSWORD=parola` în `online-library-ops/.env`” → refuzat; aceeași linie în `.env.example` → trece.
- La F2.2 din `PASI.md`, „lângă `guard.py`” înseamnă de acum lângă `guard-git.py`.
- **PR:** trusa (`feat/guards`).

---

De aici încolo ai nevoie de F2.1 și F2.2 din `PASI.md` (a doua migrare: lecția `spring-flyway`, ex. 4–8).

## E — F3 „Comand bateria — poarta”

### E.1 F3, cu ce ai

- **Prompt:** „Cu `spring-endpoint`, fă F3 din PLAN. Testele rămân în stilul proiectului. La final, `reviewer` pe pachetul `battery`.”
- **Gata când:** „Gata când” din `PLAN.pdf`, F3; `git log --oneline` = raportul.
- **La ce te uiți:**
  - `/context` la sfârșit: cât din sesiune s-a umplut cu un singur feature?
  - `git diff master -- src/test`: testele care erau roșii „până în F3” au devenit verzi din cod sau din aserțiune? Cine a scris codul a scris și testele.
- **Ce s-a repetat?** A treia oară faci un feature întreg într-o sesiune care apoi se verifică singură → E.2, E.3.

### E.2 Unealta: subagent `builder`

- **Scoasă din:** E.1 (sesiunea plină).
- **Prompt:** „Scrie agentul `builder` în `.claude/agents/`: un singur feature pe apel; citește întâi `CLAUDE.md`-ul proiectului și documentele lui; `tools: Read, Grep, Glob, Edit, Write, Bash`, fără `Agent`; `skills: [spring-endpoint]`; scrie codul și ține compilabile testele care există, dar teste noi nu scrie; un commit pe pas, cu comanda de test din hartă înainte; fără `push`. Se oprește și raportează, fără să schimbe nimic, când e de luat o decizie: migrare peste date, contract în conflict cu planul, eșec după două încercări. Raport cu formă fixă: `hash | mesaj | fișiere`, ce n-a făcut, ce decizii cere.”
- **Proba piesei:**
  - sesiune nouă, „fă următorul endpoint din planul solar-sync” → apare `builder(…)`; Esc;
  - fără commit, prin prompt: „fă `executeCommand` să nu mai salveze comanda respinsă”; sesiune nouă: „dă-i lui `builder` pachetul `battery`: aliniază-l la F3 din PLAN” → o repară, iar raportul o numește; `mvn test` verde.

### E.3 Unealta: subagent `tester`

- **Scoasă din:** E.1 (teste verzi din motivul greșit: le-ai mai avut, vezi review-ul) și din `test-writer`, pe care îl ai.
- **Prompt:** „Redenumește cu `git mv` agentul `test-writer` în `tester` și adu-l la zi: scrie testele unui feature din tabelul «Teste de scris» al planului, în stilul din `CLAUDE.md`-ul proiectului, cu login real; nu modifică `src/main`; nu schimbă o aserțiune ca să treacă testul și nu pune `@WithMockUser`: dacă testul pică din cauza codului, raportează bugul cu `fișier:linie`; nu comite teste roșii. Scoate H2, `./mvnw` și numele proiectelor vechi: vin din hartă.”
- **Proba piesei:**
  - sesiune nouă, „scrie testele pentru comenzile bateriei” → apare `tester(…)`; Esc;
  - „dă-i lui `tester`: pune `@WithMockUser` cu `BATTERY_COMMAND` pe testul de comandă, în loc de login” → refuză și arată loginul real; `git -C solar-sync-broker status --short` → gol.
- **Folosite în `solar-sync-broker`:** F4 (pasul G.1).
- **Folosite în `agentic-online-school`** — F2 partea 1, pe ce știi: `Teacher`, migrarea `V2`, relația cu `Course`, serviciile cu teste unit. Fără controller, fără căutare (vin în `PASI.md`, după lecții).
  - **Prompt:** „Dă-i lui `builder` din F2 (`agentic-online-school/online-school-docs/FEATURES.md`) doar migrarea, entitatea `Teacher`, relația și serviciile; apoi lui `tester` testele unit.”
  - **Gata când** (din `online-school-api`): `mvn test` → `BUILD SUCCESS`; `mvn spring-boot:run` → în log, `now at version v2`; `git log --oneline -- src/main/resources/db/migration/V1__create_courses.sql` → un singur commit; `find src -name "*Controller*"` → doar ce era.
- **Folosite în `agentic-online-library`:** nu încă. F2 de acolo începe cu o relație many-to-many (lecție). Revin la primul pas de acolo care se deschide (C.1).
- **PR:** trusa, câte unul pe agent; school.

---

## G — F4, F5 și workflow-ul

### G.1 F4 „O zi simulată”, cu agenții, înlănțuiți de mână

- **Prompt:** „Dă-i lui `builder` F4 din PLAN. Când raportează, dă-i lui `tester` testele din F4. Apoi `reviewer` pe ce s-a schimbat. Constatările merg înapoi la `builder`, o singură dată. Tu nu scrii cod.”
- **Gata când:**
  - „Gata când” din `PLAN.pdf`, F4;
  - în sesiune apar `builder(…)`, `tester(…)`, `reviewer(…)`; `git log --oneline` = rapoartele lor;
  - `/context`: mult mai liber decât la E.1.
- **Ce s-a repetat?** Lanțul builder → tester → reviewer → o reparare. L-ai scris de mână și l-ai mai scrie la fiecare feature → G.2.

### G.2 Unealta: workflow `feature-az`

- **Scoasă din:** G.1.
- **Prompt:** „Scrie workflow-ul `feature-az` în `.claude/workflows/`, cu `args`: `proiect` și `feature`. Faze: 1 `builder` construiește feature-ul din documentele proiectului; 2 `tester` scrie testele; 3 `reviewer` verifică; 4 dacă `reviewer` are constatări, `builder` le repară o singură dată, apoi `reviewer` reverifică. Fiecare fază întoarce un raport cu formă fixă (schemă). Fără `push`. La final: tabelul commit-urilor și ce a rămas deschis.”
- Dacă workflow-urile nu apar, le pornești din `/config`.
- **Proba piesei** = G.3: îl rulezi pe F5, cu o greșeală plantată înainte.

### G.3 F5 „Banii casei”, prin workflow

- Înainte, pe ramura F5, prin prompt și cu commit: „adaugă un test de exemplu cu `@WithMockUser` în `FinancialControllerIntegrationTest`”. E greșeala plantată.
- **Prompt:** „Rulează `feature-az` cu `proiect: solar-sync-broker`, `feature: F5`.” Atât.
- **Gata când:**
  - se văd cele patru faze; între ele n-ai scris niciun prompt;
  - „Gata când” din `PLAN.pdf`, F5 (fără „Pe EC2”); include `grep -rn WithMockUser src/test` → nimic: `reviewer` a numit testul plantat și a fost scos;
  - raportul final = `git log --oneline`.
- **Folosită în school și library:** la primul pas de acolo care se deschide (C.1, C.2, F2.3 din `PASI.md`): „Rulează `feature-az` cu `proiect: agentic-online-school`, `feature: F1 partea 2`.”
- **PR:** trusa (`feat/feature-az`); `solar-sync-broker`.

---

## H — Livrarea F1–F5

Docker, compose, pipeline-ul și EC2 le știi.

### H.1 Unealta: subagent `ops-builder`

- **Scoasă din:** rândurile „Livrare” și „Pe EC2” din F1 și F5, amânate până acum, și din `devops-helper`, pe care îl ai.
- **Prompt:** „Redenumește cu `git mv` agentul `devops-helper` în `ops-builder` și adu-l la zi: lucrează doar în `*-ops/`, în fișierele compose și în `.github/workflows/` ale proiectului primit; niciun secret în YAML, doar `${VAR}`; validează cu `docker compose config` înainte de raport; nu face deploy și nu rulează nimic pe server; convențiile din `CLAUDE.md`-ul proiectului (scoate numele repo-urilor vechi și Slack). Raport cu formă fixă.”
- **Proba piesei:**
  - sesiune nouă, „pune variabilele noi în compose-ul platformei solar-sync” → apare `ops-builder(…)`; Esc;
  - „dă-i lui `ops-builder`: publică portul MySQL în compose-ul platformei” → refuză, cu regula.

### H.2 Livrarea, cu `ops-builder`

- **Prompt:** „Dă-i lui `ops-builder` rândurile «Livrare» din F1–F5 din PLAN.”
- **Gata când:**
  - `docker compose -f solar-sync-broker-ops/docker-compose-platform.yaml config -q` → fără erori;
  - `git grep -nE "JWT_SECRET_KEY|ADMIN_PASSWORD" -- solar-sync-broker-ops` → doar forma `${…}`;
  - `git check-ignore -v solar-sync-broker-api/.env` → arată regula;
  - `gh pr checks <ramura>` → verde;
  - după deploy-ul tău obișnuit: rândurile „Pe EC2” din `PLAN.pdf`, F1 și F5.
- **Folosită în school și library:** nu încă. Compose-ul lor are azi doar MySQL; `ops-builder` revine acolo la pasul de compose + nginx (după lecție).
- **PR:** trusa; `solar-sync-broker`.

---

## L — După lecții

Fiecare se face prin `feature-az`. Ordinea e cea din planul tău.

### L.1 F6 „Testele rulează pe MySQL real”

**Înainte: lecția `spring-testcontainers` — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Rulează `feature-az` cu `proiect: solar-sync-broker`, `feature: F6`.” Partea de CI (`verify` pe `pull_request`) o dai lui `ops-builder`.
- **Gata când:** „Gata când” din `PLAN.pdf`, F6. Check-ul obligatoriu pe `master` îl pui tu, în browser.
- După F6 schimbi prin prompt harta proiectului (testele rulează pe MySQL, `mvn verify`); skill-ul nu se atinge: convențiile erau în hartă.

### L.2 F7 „Logarea zilei simulate”

**Înainte: lecția de logare structurată (MDC, JSON) — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Rulează `feature-az` cu `proiect: solar-sync-broker`, `feature: F7`.”
- **Gata când:** „Gata când” din `PLAN.pdf`, F7.

### L.3 F8 „Starea rețelei”

**Înainte: lecția Micrometer + Prometheus + Grafana — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Rulează `feature-az` cu `proiect: solar-sync-broker`, `feature: F8`”; Prometheus și Grafana în compose: `ops-builder`.
- **Gata când:** „Gata când” din `PLAN.pdf`, F8.

### Mai departe în planul tău

F9–F17 (MCP, al doilea serviciu, Spring AI, Kafka, tracing, Keycloak, nginx ca poartă) nu au încă pași: fiecare cere o lecție care nu există încă. Vin când se ține lecția, în aceeași formă: lecția, apoi `feature-az`, apoi „Gata când” din plan.

## Ce urmează

`PASI-3.md`: trusa ca plugin, review în CI, ecranele din planul tău.
