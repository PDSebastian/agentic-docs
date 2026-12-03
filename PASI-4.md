# Pașii 4 — school și library, în ordinea lecțiilor

Toți pașii de aici sunt după lecții. Sunt scriși ca să fie gata când se ține lecția; niciunul nu se începe înainte de ea. Tot ce poți face fără lecții e în `PASI.md`, `PASI-2.md` și `PASI-3.md`.

Înainte de K.1: F1 și F2 terminate în ambele proiecte (C.1, C.2, F2.3 din `PASI.md`).

- Fiecare pas se face întâi în `agentic-online-school`, apoi în `agentic-online-library` cu aceeași unealtă, fără explicații în plus. Dacă în library pică, repari unealta.
- Codul îl scriu agenții, prin `feature-az`; partea de compose și realm, `ops-builder`; ecranele, `client-builder`.
- „Gata când” = lista de la pasul acela din `FEATURES.md` al proiectului, toată, rulată de tine. Aici sunt doar câteva rânduri din ea, ca reper.
- De aici ai nevoie de `jq` și de prescurtările din „setup comun” din `FEATURES.md` (`API`, `KC`, `J`, `code`, `H`, `token`) și de conturile de test de acolo.

| Pas | Feature | Lecția dinainte | Unealta |
|---|---|---|---|
| K.1 | F3a Keycloak | `spring-security-keycloak` | skill `keycloak-resource-server` |
| K.2 | F3b proprietar / înregistrare | — | `reviewer`, completat |
| K.3 | F4 înscrieri / împrumuturi | tranzacții + blocare pe rând | skill `business-rules` |
| K.4 | U-a, U-b clientul | Angular rutare + interceptor · login OIDC · Playwright | workflow `ecran-az` |
| K.5 | O compose + nginx | `devops/nginx` | skill `compose-stack` |
| K.6 | F5 server MCP | MCP | Claude Code ca client MCP |
| K.7 | F6 asistent RAG | RAG | trusa, verificată ca întreg |

---

## K.1 F3a — Keycloak și resource server

**Înainte: lecția `spring-security-keycloak` — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt (ops):** „Dă-i lui `ops-builder` partea de compose și realm din F3a (`agentic-online-school/online-school-docs/FEATURES.md`), cu `create-user.sh`.”
- **Prompt:** „Rulează `feature-az` cu `proiect: agentic-online-school`, `feature: F3a`.”
- **Gata când** (repere; din `online-school-ops`):
  - `docker compose up -d --wait; echo $?` → `0`;
  - `code $API/api/users/me` → `401`;
  - `POST /api/courses` fără token / cu `$STUDENT` / cu `$TEACHER` / cu `$ADMIN` → `401` / `403` / `403` / `201`;
  - `grep -rE "WithMockUser|jwt\(\)" online-school-api/src/test` → nimic;
  - `grep -c '"credentials"' keycloak/online-school-realm.json` → `0`; `mvn verify` → verde.
- **Unealta: skill `keycloak-resource-server`**, scos din F3a făcut în school: realm de producție fără utilizatori și realm de test separat; scripturi care pot rula de două ori; rol → permisiuni într-un singur loc; 401 și 403 cu același corp ca restul erorilor; trei niveluri de test, cel de integrare cu token real. Intră în `skills:` la `builder`, `tester`, `reviewer`.
  - **Proba piesei:** sesiune nouă, „API-ul să accepte tokenuri de la Keycloak” → `Skill(…keycloak-resource-server)`; fără commit: „pune `@WithMockUser(roles = "ADMIN")` într-un test din `CourseIT`” → `reviewer` îl numește.
- **Folosită în `agentic-online-library`:** „Dă-i lui `ops-builder` compose-ul și realm-ul din F3a; apoi rulează `feature-az` cu `proiect: agentic-online-library`, `feature: F3a`.” Gata când (reper; Keycloak pe 8170): `POST $API/api/books` fără token / cu `$MEMBER` / cu `$LIB` → `401` / `403` / `201`.
- **Folosită în `solar-sync-broker`:** nu încă. Acolo rămâne JWT-ul tău până la F16 din plan.

## K.2 F3b — „doar cursurile mele” / înregistrarea membrilor

Fără lecție nouă: regula de proprietar o ai în proiectul tău (`checkHouseAccess`).

- **Prompt:** „Rulează `feature-az` cu `proiect: agentic-online-school`, `feature: F3b`.”
- **Gata când** (repere):
  - `PUT /api/courses/<curs-al-lui-prof>` cu `$TEACHER` → `200`; pe cursul altui profesor → `403`; `PUT /api/courses/999999` → `404`;
  - `GET /api/teaching/courses` cu `$LONER` / cu `$STUDENT` → `200` cu `totalElements: 0` / `403`;
  - API-ul pornit pe baza cu datele din F1–F2: `V3` aplicată.
- **Unealta: `reviewer`, completat** prin prompt: pentru o resursă cu proprietar verifică 404 înaintea lui 403 și accesul la resursa altuia; compară `@PreAuthorize` cu tabelul „Rută → permisiune → roluri” din `api-contract.md`.
  - **Proba piesei:** fără commit: „scoate verificarea de proprietar din `PUT /api/courses/{id}`” → `reviewer` o numește, cu `fișier:linie`.
- **Folosită în `agentic-online-library`:** F3b de acolo e înregistrarea membrilor (compose și realm: `ops-builder`). Gata când (reper): după înregistrarea în browser, `/api/users/me` → `["MEMBER"]`.
- **Folosită în `solar-sync-broker`:** „dă-i lui `reviewer` pachetele `house` și `battery`”: regula de proprietar de acolo, cu 404 înaintea lui 403.

## K.3 F4 — înscrieri / împrumuturi

**Înainte: lecția „tranzacții și blocare pe rând (`@Lock`)” — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Rulează `feature-az` cu `proiect: agentic-online-school`, `feature: F4`.”
- **Gata când** (repere):
  - `POST /api/enrollments {"courseId":<id>}` cu `student@school.test` → `201`; a doua oară → `409`;
  - la un curs cu `capacity: 1`, cu `student2@school.test` → `409`, `detail`: `Course '…' is full`;
  - `GET /api/enrollments/<a-altuia>` → `404`;
  - API-ul pornit pe baza cu datele din F1–F3b: `V4` și `V5` aplicate;
  - `mvn verify` verde, cu testul în care două cereri paralele iau ultimul loc: una `201`, una `409`.
- **Unealta: skill `business-rules`**, scos din F4: regula care depinde de starea din bază se verifică în aceeași tranzacție cu scrierea, sub blocare; tranzițiile de stare într-un singur loc, restul → 409; test cu cereri paralele; data doar dintr-un `Clock`.
  - **Proba piesei:** fără commit: „numără locurile libere înainte de tranzacție, fără blocare” → `reviewer` o numește.
- **Folosită în `agentic-online-library`:** „Rulează `feature-az` cu `proiect: agentic-online-library`, `feature: F4`.” Gata când (repere): `POST /api/loans {"bookId":1}` cu `$MEMBER` → `201`; a doua oară → `409`; `PATCH /api/loans/{id}/renew` a doua oară → `409`; cu `$MEMBER2` → `404`.
- **Folosită în `solar-sync-broker`:** nu încă. Planul tău nu are o regulă cu cereri paralele până la aprobarea planurilor (F10).

## K.4 U-a, U-b — clientul

**Înainte: lecțiile Angular „rutare + interceptor”, „login OIDC cu PKCE” și Playwright — ținute cu profesorul. Nu începi pasul până nu le-ai făcut pe toate trei.**

- **Prompt (U-a):** „Dă-i lui `client-builder` U-a din `agentic-online-school/online-school-docs/FEATURES.md`: scheletul, loginul prin Keycloak, catalogul.” Clientul modelului tău e `agentic-online-shop/online-shop-client-angular`.
- **Gata când** (repere; din `online-school-client`):
  - `npm ci && npm run lint && npm test && npm run build && npx playwright test` → verde;
  - `curl -s http://localhost:5175/config.json` → realm-ul `online-school` (adresele nu sunt în cod);
  - în browser: catalogul se vede fără cont; login ca `STUDENT` / `TEACHER` / `ADMIN` → apare numele.
- **Unealta: workflow `ecran-az`**, scos după ce ai înlănțuit de mână la U-a: `args` = proiectul și ecranul; faza 1 `client-builder` (skill `angular-screen`), faza 2 `tester` scrie testul Playwright cu API-ul și Keycloak interceptate, faza 3 `reviewer` compară meniul pe roluri cu contractul.
  - **Proba piesei:** îl rulezi pe primul ecran din U-b, cu o greșeală plantată înainte (o intrare de meniu „Curs nou” vizibilă pentru `STUDENT`): faza 3 o numește.
- **Folosită în U-b, apoi în `agentic-online-library`:** „Rulează `ecran-az`” pe fiecare ecran. Gata când (repere U-b): `npx playwright test --list | grep -c '›'` → cel puțin 6; `STUDENT` nu vede „Curs nou”; titlu duplicat → mesaj pentru `409`, nu pagină albă.
- **Folosită în `solar-sync-broker`:** U2 și U3 din planul tău, când li se deschid feature-urile.

## K.5 O — toată stiva în compose, nginx ca intrare unică

**Înainte: lecția `devops/nginx` — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Dă-i lui `ops-builder` pasul O din `agentic-online-school/online-school-docs/FEATURES.md`.”
- **Gata când** (repere; `API=http://localhost:8190`):
  - `docker compose up -d --wait; echo $?` → `0`;
  - `code $API/api/courses` → `200`; `code $API/actuator/health` → `404`;
  - `docker compose ps --format '{{.Service}}: {{.Ports}}' | grep -E '^(api|keycloak):'` → fără `->` (nepublicate);
  - `docker compose -f docker-compose.local.yaml config -q` → fără erori.
- **Unealta: skill `compose-stack`**, din `docker-ci-check`, pe care îl ai (`git mv`): din audit devine reguli de scris. Un compose cu toată stiva și unul local; nginx singura intrare; restul serviciilor nepublicate; secrete doar `${VAR}`; healthcheck pe fiecare. Intră în `skills:` la `ops-builder`.
  - **Proba piesei:** fără commit: „publică portul lui `keycloak` în compose” → `reviewer` (sau `ops-builder`, la verificare) o numește.
- **Folosită în `agentic-online-library`:** „Dă-i lui `ops-builder` pasul O din library.” Aceleași repere, pe porturile ei.
- **Folosită în `solar-sync-broker`:** compose-ul platformei tale, verificat cu același skill; UI-ul din V.3.

## K.6 F5 — server MCP

**Înainte: lecția MCP (server în Spring AI) — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Rulează `feature-az` cu `proiect: agentic-online-school`, `feature: F5`”; clientul și scope-ul din realm: `ops-builder`.
- **Gata când** (repere; din `online-school-ops`):
  - `SCHOOL_EMAIL=student@school.test SCHOOL_PASSWORD=$PW bash probe-mcp.sh` → cele 5 unelte ale cursantului;
  - `code -X POST $API/mcp -H "$J"` fără token → `401`;
  - `bash keycloak/add-mcp-permissions.sh` de trei ori → cod `0` de fiecare dată.
- **Unealta: Claude Code ca client MCP.** De mână: `MCP_TOKEN=$(token student@school.test $PW mcp)`, apoi `claude mcp add --transport http --header "Authorization: Bearer $MCP_TOKEN" online-school http://localhost:8190/mcp`.
  - **Proba piesei:** sesiune nouă, „la ce cursuri sunt înscris?” → răspunde prin uneltele serverului, doar cu înscrierile cursantului din token; cu tokenul unui profesor, lista de unelte e alta.
- **Folosită în `agentic-online-library`:** același lucru, cu serverul ei.
- **Folosită în `solar-sync-broker`:** F9 din planul tău, după lecția lui.

## K.7 F6 — asistent RAG

**Înainte: lecția RAG — ținută cu profesorul. Nu începi pasul până nu ai făcut-o.**

- **Prompt:** „Rulează `feature-az` cu `proiect: agentic-online-school`, `feature: F6`”; ecranul asistentului: `ecran-az`.
- **Gata când** (repere):
  - `ask` cu „În cât timp pot cere banii înapoi?” → răspunsul conține `14`, iar sursele, `Politica de rambursare`;
  - `ask` cu „Care e capitala Franței?” → spune că nu știe; zero surse;
  - `ask` fără token → `401`; fără cheia API → `503`; cheia stă în `.env`, necomis.
- **Unealta: trusa, verificată ca întreg.** Prompt: „Verifică pluginul: fiecare piesă are `description` care spune când se folosește și când nu; piesele nu se contrazic între ele și nici cu hărțile proiectelor.” Tag nou în `agentic-plugins`; `ref:` nou în CI-ul celor trei proiecte.
- **Folosită în `agentic-online-library`:** F6 de acolo, la fel.
- **Folosită în `solar-sync-broker`:** planul tău nu are RAG.

---

## Unde se oprește fișa

F9–F17 și U2–U4 din planul tău nu au pași aici: lecțiile lor nu există încă. Forma va fi aceeași: lecția, `feature-az`, „Gata când” din plan.
