# Pașii 3 — trusa merge fără tine; ecranele

Continuă `PASI-2.md`. Două linii, independente una de alta:

| Pas | Ce | Unealta | Poți acum? |
|---|---|---|---|
| P.1 | trusa devine plugin | plugin `agentic-toolkit` | da, imediat după D.2 |
| P.2 | review pe fiecare PR | review în CI | da, după P.1 |
| U.0–U.4 | U1 din planul tău, partea 1: login, „Casa mea”, comandă, istoric | skill `angular-screen`, subagent `client-builder` | după F4 (G.1) |
| V | U1 partea 2, testul Playwright, UI-ul pe EC2 | — | după lecții (la sfârșit) |

Pluginul îl poți face devreme, cu uneltele pe care le ai atunci. După P.1, unde o fișă spune `.claude/…`, piesa se scrie în `agentic-plugins/plugins/agentic-toolkit/…`; fiecare unealtă nouă înseamnă un tag nou și pluginul reîncărcat.

---

## P.1 Unealta: plugin `agentic-toolkit`

GitHub, Actions și secretele din CI le știi. Nou e doar forma pluginului.

- **Scoasă din:** trusa ta. Azi merge doar când pornești Claude din folderul de lucru; pe PR, în CI, nu există.
- **De mână:** lângă folderul de lucru, nu în el: `gh repo create agentic-plugins --private --clone`. Sesiunea o pornești din folderul de lucru, cu `claude --add-dir ../agentic-plugins`.
- **Prompt:** „Mută trusa din `.claude/` în `../agentic-plugins`, ca plugin `agentic-toolkit`: `.claude-plugin/marketplace.json` (magazinul `agentic-plugins`, un singur plugin), `.gitattributes` cu `* text=auto eol=lf`, `plugins/agentic-toolkit/.claude-plugin/plugin.json`, `skills/`, `agents/`, `hooks/hooks.json` cu scripturile Python, `workflows/`; comenzile hook-urilor prin `${CLAUDE_PLUGIN_ROOT}`. În `.claude/` rămâne doar `settings.local.json`, ca piesele să nu existe de două ori. Mută și `validate-toolkit.yml`, adaptat la căile noi. `CLAUDE.md` rămâne în folderul de lucru.”
- **De mână, după:** din `agentic-plugins`: commit, `git tag v0.1.0`, `git push origin main v0.1.0`.
- **Proba piesei:**
  - `claude plugin validate ../agentic-plugins` → `Validation passed`;
  - într-o sesiune: `/plugin marketplace add ../agentic-plugins`, `/plugin install agentic-toolkit@agentic-plugins`, `/reload-plugins`;
  - `/agents` → numele au prefix: `agentic-toolkit:reviewer` (și restul); `ls -A .claude` → doar `settings.local.json`;
  - gărzile țin și din plugin: „fă un commit gol direct pe `master` în solar-sync-broker” → refuzat;
  - skill-urile se încarcă la fel: repeți proba de la A.3 („vreau un endpoint nou…” → `Skill(agentic-toolkit:spring-endpoint)`).
- **Folosită în school, library, `solar-sync-broker`:** pluginul e instalat la tine, deci e același în toate trei; proba e P.2.
- **PR:** în trusă, scoaterea pieselor din `.claude/`; `agentic-plugins` pornește cu `v0.1.0`.

## P.2 Unealta: review în CI

- **Scoasă din:** `reviewer` rulează doar când îl chemi tu. PR #3 a stat cu o descriere care nu se potrivea cu commit-ul, fără ca nimic să-l oprească.
- **De mână** (în `solar-sync-broker`; tokenurile le lipești doar în terminal):
  - `claude setup-token`, apoi `gh secret set CLAUDE_CODE_OAUTH_TOKEN`;
  - pe GitHub, un fine-grained token doar pentru `agentic-plugins`, Contents: Read-only; apoi `gh secret set PLUGINS_STORE_TOKEN`.
- **Prompt (în `agentic-plugins`):** „Adaugă în plugin skill-ul `diff`: review pe un diff primit la intrare, cu regulile lui `reviewer` și cu ce se vede într-un diff din regulile gărzilor (permisiune care nu există în enum, migrare comisă modificată, `.env`, secret în clar, `@WithMockUser`). La rădăcina magazinului: `verdict.schema.json` (`blocant`; `motive` cu `fisier`, `linie`, `mesaj`) și `review.sh <bază> <ramură> <plugin>`: face diff `<bază>...<ramură>`, rulează `claude -p "/<plugin>:diff"` cu `--plugin-dir`, fără alte unelte, cu `--json-schema`, scrie verdictul ca text (și în `$GITHUB_STEP_SUMMARY`, dacă există) și iese cu cod diferit de 0 când e blocant.” Apoi tag `v0.2.0`.
- **Prompt (în `solar-sync-broker`):** „În `.github/workflows/build-push.yaml` adaugă jobul `claude-review`, doar pe `pull_request`: checkout cu tot istoricul; aduce `PDSebastian/agentic-plugins` la tag-ul `v0.2.0`, cu secretul `PLUGINS_STORE_TOKEN`; rulează `review.sh` cu ramura de bază a PR-ului, `HEAD` și `agentic-toolkit`, cu `CLAUDE_CODE_OAUTH_TOKEN`; Claude Code instalat la versiunea mea (`claude --version`). Permisiuni `contents: read`. Nicio cheie în fișier.”
- **Proba piesei:**
  - local, din `solar-sync-broker`, pe o ramură cu o greșeală: `bash ../../agentic-plugins/review.sh master <ramura> agentic-toolkit; echo $?` → verdict cu `fișier:linie` și cod diferit de `0`;
  - PR de probă, ramura `probe/ci-permisiune` (un `hasAuthority('house:view')` pus prin prompt): `gh pr checks probe/ci-permisiune --watch` → `claude-review` roșu, cu fișierul și linia în Summary;
  - un PR curat → verde; închizi PR-ul de probă și ștergi ramura;
  - `git grep -n -e "sk-ant" -e "github_pat"` în ambele repo-uri → nimic; `gh secret list` → cele două secrete.
- **Folosită în `agentic-online-school` și `agentic-online-library`** (acolo nu există CI):
  - **Prompt:** „Adaugă `.github/workflows/ci.yml`, pe `pull_request`: un job cu `mvn -B test` în `online-school-api` și același job `claude-review` ca în `solar-sync-broker`.” Secretele le pui și acolo, de mână.
  - **Gata când:** PR de probă care modifică `V1__create_courses.sql` → `claude-review` roșu; PR curat → verde. La fel în library.
- **PR:** `agentic-plugins`, `solar-sync-broker`, school, library.

---

## U — U1 din planul tău, partea 1

După F4 (ai nevoie de comenzi și de datele demo). Faci doar ce ai dovedit în Angular: componente standalone, signal-uri, `HttpClient`, antetul `Authorization` pus de mână, `proxy.conf.json`. O singură pagină, cu secțiuni; fără rutare, fără interceptor, fără Playwright (vin la V, după lecții). „Gata când” e local, în browser; cel din plan, pe EC2, vine tot la V.

### U.0 Contractul ecranelor

Planul descrie paginile, dar nu are un contract pentru ele. Îl ceri și îl aprobi tu.

- **Prompt:** „Din U1 din PLAN și din `solar-sync-broker-docs/openapi.yaml` propune `solar-sync-broker-docs/ECRANE.md`: pentru fiecare secțiune (login, Casa mea, comandă, istoric), ce arată, ce rută cheamă, ce stări are (se încarcă, eroare, gol) și ce mesaj apare la 401, 403, 404. Nu scrie cod. Nu inventa rute.”
- **Gata când:** fiecare rută din `ECRANE.md` există în `openapi.yaml` (`grep -n "<ruta>" solar-sync-broker-docs/openapi.yaml`, pe fiecare); ai citit și ai spus „da”.

### U.1 Login și „Casa mea”

- **Prompt:** „În `solar-sync-broker-client/` fă aplicația Angular, după `ECRANE.md`: componente standalone și signal-uri, o singură pagină, fără rutare. Formular de login → `/auth/login`; tokenul stă într-un signal și se pune de mână pe cereri. După login, secțiunea «Casa mea»: bateria. Un serviciu per resursă, cu tipurile din `openapi.yaml`. Cererile merg prin `proxy.conf.json` spre `localhost:8081`. Erorile apar ca mesaj, din `ApiErrorResponse`.”
- **Gata când** (API-ul pornit cu profilul `demo`, din F4; `npm start`):
  - `npm run build` → fără erori;
  - `localhost:4200`: login cu `owner1@solar.ro` → SoC 50, puteri 3 / 3 kW;
  - parolă greșită → mesaj, nu pagină albă;
  - în DevTools, Network: cererea spre `/battery` are `Authorization: Bearer …`.

### U.2 Comanda

- **Prompt:** „Adaugă secțiunea «Comandă» din `ECRANE.md`: CHARGE / DISCHARGE / IDLE și puterea în kW; după răspuns, SoC-ul se actualizează fără reîncărcare.”
- **Gata când** (valorile din planul tău, F3):
  - CHARGE 2 kW pe SoC 50 → SoC 69 și `SUCCESS`;
  - CHARGE 90 kW → `REJECTED`, cu motivul afișat;
  - `npm run build` → fără erori.
- **Ce s-a repetat?** Serviciu cu tipurile din contract → signal de stare → se încarcă / eroare / gol → mesaj din `ApiErrorResponse`. A doua oară la fel → U.3.

### U.3 Unelte: skill `angular-screen` și subagent `client-builder`

- **Scoase din:** U.1 + U.2 și din `angular-helper`, pe care îl ai.
- **Prompt (skill):** „Din cele două secțiuni făcute scoate skill-ul `angular-screen`: pașii unui ecran (tipuri din contract, serviciu, stare, mesaje de eroare), în ordine. Convențiile proiectului (structura folderelor, cum ajunge tokenul pe cerere, adresa API-ului) stau în `CLAUDE.md`-ul lui, nu în skill. Fără cuvinte din domeniu.”
- **Prompt (agent):** „Redenumește cu `git mv` `angular-helper` în `client-builder` și adu-l la zi: lucrează doar în `*-client/`; `skills: [angular-screen]`; un ecran pe apel, din `ECRANE.md`; `npm run build` înainte de raport; fără `push`; scoate numele proiectelor vechi și regulile pe care nu le ai în cod (interceptor). Raport cu formă fixă.”
- **Proba piesei:**
  - sesiune nouă, „vreau un ecran nou în clientul solar-sync” → apar `client-builder(…)` și skill-ul; Esc;
  - fără commit, prin prompt: „în secțiunea de comandă pune adresa `http://localhost:8081` direct în componentă”; sesiune nouă: „verifică `solar-sync-broker-client` față de skill-ul angular-screen” → o numește; `restore .`.
- După P.1 uneltele noi se scriu direct în `agentic-plugins`, cu tag nou.

### U.4 Istoricul, cu `client-builder`

- **Prompt:** „Dă-i lui `client-builder` secțiunea «Istoric» din `ECRANE.md`.” Atât.
- **Gata când:**
  - comenzile de la U.2 apar în listă, cele mai noi primele; cea respinsă are motivul;
  - cu `owner2@solar.ro` pe casa 1 → mesajul de acces interzis, nu o pagină goală;
  - `npm run build` → fără erori; raportul = `git log --oneline`.
- **Folosite în school și library:** nu încă. Clientul de acolo cere login prin Keycloak, rutare și teste Playwright: trei lecții. Revin la pasul de client de acolo.
- **PR:** trusa (sau `agentic-plugins`); `solar-sync-broker`.

---

## V — După lecții

### V.1 U1 partea 2: rute și interceptor

**Înainte: lecția Angular „rutare + interceptor” — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Dă-i lui `client-builder`: secțiunile devin pagini cu rute; tokenul îl pune un interceptor; 401 duce la login.” Regulile noi intră în `CLAUDE.md`-ul proiectului și, ce e general, în `angular-screen`.
- **Gata când:** aceleași verificări ca la U.1, U.2, U.4; `grep -rn "Authorization" src/app` → un singur loc, interceptorul.

### V.2 Testul de la un capăt la altul

**Înainte: lecția Playwright — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Dă-i lui `tester` testul din U1: login → comandă → apare în istoric.”
- **Gata când:** `npx playwright test` → verde; schimbi de mână valoarea așteptată a SoC-ului → roșu; o pui la loc.

### V.3 UI-ul în compose și pe EC2

**Înainte: lecția `devops/nginx` — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Dă-i lui `ops-builder` rândul «Ops» din U1 din PLAN.”
- **Gata când:** „Gata când” din `PLAN.pdf`, U1, pe EC2.

### Mai departe

U2 vine după F8, U3 după F10, U4 după F16: fiecare după lecțiile feature-ului de care depinde.

## Ce urmează

`PASI-4.md`: restul din school și library, în ordinea lecțiilor.
