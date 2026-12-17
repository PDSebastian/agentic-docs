# Pașii

Iei ce ai învățat (Spring Boot, JPA, securitate cu JWT, Docker, nginx, Angular până la api-calls) și îl transformi în unelte AI în trusă (`agentic-toolkit`). Fiecare unealtă o scoți din exemplul cel mai bun: `agentic-online-shop` (modelul) sau `solar-sync-broker` (codul tău). Nu scrii cod de mână: i-l ceri lui Claude.

Fiecare pas are trei părți. **Scoate** creează unealta în trusă. **Aplicarea 1** o folosește în `agentic-online-school`. **Aplicarea 2** o folosește în `agentic-online-library`, într-o sesiune nouă, doar cu promptul de un rând. Bifele sunt „Gata când”, iar output-ul îl lipești în PR. Dacă la Aplicarea 2 a trebuit să-i explici ceva în plus, repari unealta și reiei Aplicarea 2. Unealta gata o copiezi din trusă în `.claude/` din school și din library. Ordinea feature-urilor e cea din `PLAN.md`-ul lor: F1 → F3a → O → U-a → F2 → F3b → F4. Unealta ia convențiile proiectului (pachetul pe feature, `Clock`, tipurile de coloane) din `CLAUDE.md` și docs-urile lui, nu le scrie în ea.

Commit-urile din solar le citești cu `git show <sha>` (sunt pe ramurile PR-urilor tale, nu pe `master`). Aplicările 3 pe solar le faci pe ramura `fix/flyway-baseline-on-migrate`.

Lucrezi pe Windows: comenzile le rulezi în Git Bash, cu `mvn` (nu `./mvnw`) și `python` (nu `python3`); Docker Desktop pornit înainte de pașii cu compose. API-ul îl pornești cu `mvn spring-boot:run` într-un terminal separat și îl oprești cu Ctrl+C.

Local: MySQL din `*-api/docker-compose.yaml` (`docker compose up -d --wait`), apoi, după pasul 1, `export DB_PASSWORD=school` (library: `library`) și `mvn spring-boot:run`; pentru client, `docker compose up -d --build` în `*-client`, apoi `npm start`. Pe server: doar `*-ops/docker-compose.yaml`.

## Pasul 1 — skill `spring-config-secrets`
Ai citit deja secretele doar din env în solar (`f82952f`). Scoți tot din solar, pentru că acolo ai făcut-o tu, cu `.env.example`.
**Scoate:** „Actualizează skill-ul spring-config-secrets după commit-ul meu f82952f: parolele și cheile se scriu ${VAR} fără valoare implicită (DB_USERNAME își păstrează valoarea implicită); .env.example din *-ops conține doar numele, fără valori; .gitignore are .env, .env.* și !.env.example.”
**Aplicarea 1 (school):** „Folosește spring-config-secrets pe online-school-api și online-school-ops.”
**Aplicarea 2 (library):** „Folosește spring-config-secrets pe online-library-api și online-library-ops.”
**Aplicarea 3 (solar):** „Folosește spring-config-secrets pe cele două compose din solar-sync-broker: root/root ajung în .env.”
- [ ] `grep -nE 'password: \$\{[A-Z_]+:' */src/main/resources/application.yaml` nu întoarce nimic, în school și library; în solar, `grep -n 'root' solar-sync-broker-api/docker-compose.yaml solar-sync-broker-ops/docker-compose-platform.yaml` nu mai arată parole;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 2 — skill `jpa-entity`
Ai scris deja entități cu relații în solar (`db0db04`: `@ManyToOne` LAZY). Scoți din shop (`dba80c1`: `Product` + `ProductRepository`), pentru că e pe Boot 4, ca school și library, și fără `@Data`.
**Scoate:** „Scrie skill-ul jpa-entity după dba80c1 din agentic-online-shop și db0db04 din solar: entitate cu Lombok fără @Data, constrângerile din STRUCTURA_BD.md, @ManyToOne LAZY cu @JoinColumn, repository cu query-uri derivate.”
**Aplicarea 1 (school):** „Folosește jpa-entity pentru Course din F1.”
**Aplicarea 2 (library):** „Folosește jpa-entity pentru Book din F1.”
- [ ] `mvn -q compile` trece în ambele, iar `grep -rn "@Data" src/main` nu întoarce nimic;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 3 — skill `flyway-migration`
Ai făcut deja migrări în solar (`1e0bc5e`, `86c7001`). Scoți din shop (`dba80c1`), pentru că acolo migrarea e în același commit cu entitatea și nu se rupe ulterior.
**Scoate:** „Actualizează skill-ul flyway-migration după dba80c1 din agentic-online-shop: se aplică oriunde pom.xml are Flyway (scoate tabelul cu online-school); entitatea și migrarea merg în același commit; o migrare existentă nu se editează, nu se șterge și nu se sparge.”
**Aplicarea 1 (school):** „Folosește flyway-migration pentru Course: V1__create_courses.sql.”
**Aplicarea 2 (library):** „Folosește flyway-migration pentru Book.”
- [ ] după `docker compose up -d --wait` în `online-school-api` (library: `online-library-api`) și `export DB_PASSWORD=school` (library: `library`), `mvn spring-boot:run` pornește fără `Schema-validation`, iar `curl -s localhost:8090/actuator/health` (library: 8070) dă `UP`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 4 — skill `spring-endpoint`
Ai făcut deja CRUD în solar (`d99f677`). Scoți din shop (`7d8ddc7`, `3be7d84`), pentru că e F1-ul pe care îl copiază school și library, cu același contract.
**Scoate:** „Redenumește cu git mv new-spring-feature în spring-endpoint și rescrie-l după 7d8ddc7 și 3be7d84 din agentic-online-shop: DTO record, mapper final, CommandService și QueryService cu Impl, controller cu 201 + Location și DELETE 204. Folosește mvn. Înlocuiește new-spring-feature cu spring-endpoint și în README.md și CLAUDE.md din trusă.”
**Aplicarea 1 (school):** „Folosește spring-endpoint pentru cele 5 rute din F1.”
**Aplicarea 2 (library):** „Folosește spring-endpoint pentru F1.”
- [ ] `curl -si -X POST localhost:8090/api/courses -H 'Content-Type: application/json' -d '{"title":"Java F1","description":"d","price":100,"capacity":5}'` dă `201` și `location` (library: pe 8070, `/api/books`); 404 și 409 corecte vin abia la pasul 5, aici contează doar `201` + `Location`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 5 — skill `spring-error-handling`
Ai mapat deja erorile în OnlineSchool (`2e6076a`) și în solar (`7ff2385`). Scoți din shop (`3be7d84`, `d652ede`), pentru că acolo erorile sunt `ProblemDetail`, ca în contractul din school și library.
**Scoate:** „Actualizează skill-ul spring-error-handling după 3be7d84 și d652ede din agentic-online-shop: forma erorii o ia din api-contract.md; NotFound → 404, AlreadyExists → 409, validare → 400 cu errors pe câmp, 500 fără mesajul excepției.”
**Aplicarea 1 (school):** „Folosește spring-error-handling pe F1.”
**Aplicarea 2 (library):** „Folosește spring-error-handling pe F1.”
- [ ] același `POST` de două ori dă `409` cu `detail`, iar `/api/courses/999999` dă `404` (library: ISBN și `/api/books/999999`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 6 — skill `jwt-auth`
Ai făcut deja login cu JWT propriu în solar (`b0e3b30`, `6d38050`, `e22b970`), dar review-urile tale au găsit acolo escaladare la register și parole în JSON. Scoți din shop (`6834631` filtrul și config-ul, `6a006ae` register și login, `9642335` secretele din env), pentru că e același JWT, fără greșelile acelea.
**Scoate:** „Scrie skill-ul jwt-auth după 6834631, 6a006ae și 9642335 din agentic-online-shop: register și login publice, filtrul JWT, cheia din env, GET /api/users/me, CORS din CORS_ALLOWED_ORIGINS, 401 în forma din api-contract.md.”
**Aplicarea 1 (school):** „Folosește jwt-auth pentru F3a.”
**Aplicarea 2 (library):** „Folosește jwt-auth pentru F3a.”
- [ ] tokenul de la `POST /api/auth/login` dă `200` pe `/api/users/me`, iar fără token răspunsul e `401`, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 7 — skill `spring-permissions`
Ai legat deja permisiunile de rol în solar (`514c164`), dar acolo `house:view` și `HOUSE_VIEW` nu se potrivesc de 3 runde. Scoți din shop (`6834631` regulile din `SecurityConfig`, `74f6ad7` testele pe roluri), pentru că acolo numele permisiunilor se potrivesc și sunt testate.
**Scoate:** „Actualizează skill-ul spring-permissions după 6834631 și 74f6ad7 din agentic-online-shop: rolul dă permisiunile, din cod; numele permisiunilor vin din api-contract.md; @PreAuthorize pe scrieri; register nu poate alege rolul.”
**Aplicarea 1 (school):** „Folosește spring-permissions pe rutele din F1 și F3a (STUDENT, TEACHER, ADMIN).”
**Aplicarea 2 (library):** „Folosește spring-permissions pe F1 și F3a.”
- [ ] `POST /api/courses` cu tokenul unui `STUDENT` dă `403`, iar cu `ADMIN` dă `201` (library: `MEMBER` / `LIBRARIAN`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 8 — skill `spring-integration-tests`
Ai scris deja teste cu login real în solar (`b0e3b30` `LoginTestHelper`, `1251212` `HouseSecurityIT`). Scoți tot din solar, pentru că acolo testele pornesc de la `/login`, nu de la `@WithMockUser`.
**Scoate:** „Actualizează skill-ul spring-integration-tests după b0e3b30 și 1251212: @SpringBootTest și MockMvc pe H2, profilul test, token luat de la /api/auth/login printr-un helper, fără @WithMockUser, câte un caz pentru 401, 403 și 201.”
**Aplicarea 1 (school):** „Folosește spring-integration-tests pe rutele de scriere din F1.”
**Aplicarea 2 (library):** „Folosește spring-integration-tests pe F1.”
- [ ] `mvn test` e verde, iar `grep -rn WithMockUser src/test` nu întoarce nimic, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 9 — agent `security-reviewer`
Ai avut deja în solar greșelile de securitate pe care le caută agentul: escaladare la register (B2, `1251212`), `house:view` vs `HOUSE_VIEW`, secrete în cod (`f82952f`). Scoți din solar, pentru că acolo sunt greșelile tale.
**Scoate:** „Redenumește cu git mv spring-reviewer în security-reviewer și rescrie-l după 1251212 și f82952f: caută escaladarea de rol la register, nepotriviri între numele permisiunilor din @PreAuthorize și cele din cod, secrete în cod și parole în răspunsuri, raportează cu fișier:linie. Doar citește: fără Edit și fără Write.” Proba: îl rulezi o dată pe solar, fără să-i spui unde, și trebuie să găsească singur `house:view`.
**Aplicarea 1 (school):** „Cheamă security-reviewer pe ramura feat/f3a.”
**Aplicarea 2 (library):** „Cheamă security-reviewer pe feat/f3a.”
- [ ] raportul are constatări cu `fișier:linie` sau spune explicit „nimic”, iar `git status` e curat după rulare;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 10 — skill `dockerfile`
Ai scris deja Dockerfile în Sebi-OnlineShop (`b69fdc9`) și în solar (`342d149`). Scoți din shop (`7494334`), pentru că acolo build-ul e multi-stage și imaginea e mică.
**Scoate:** „Scrie skill-ul dockerfile după 7494334 din agentic-online-shop și b69fdc9 din Sebi-OnlineShop: multi-stage, EXPOSE pe portul din application.yaml, curl în imagine pentru healthcheck, fără secrete în imagine.”
**Aplicarea 1 (school):** „Folosește dockerfile pe online-school-api/Dockerfile.”
**Aplicarea 2 (library):** „Folosește dockerfile pe online-library-api.”
- [ ] `docker build -t school-api online-school-api` trece, iar `docker run --rm --entrypoint curl school-api --version` merge (la fel la library);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 11 — skill `compose-service`
Ai scris deja compose în solar (`342d149`, `f82952f`). Scoți din shop (`76aed66`, `a7810a6`), pentru că acolo fiecare serviciu are env din `.env` și healthcheck.
**Scoate:** „Scrie skill-ul compose-service după 76aed66 și a7810a6 din agentic-online-shop: build sau imagine, env din .env, depends_on cu condition: service_healthy, healthcheck, restart: unless-stopped.”
**Aplicarea 1 (school):** „Folosește compose-service: serviciul api în online-school-ops.”
**Aplicarea 2 (library):** „Folosește compose-service: api în online-library-ops.”
- [ ] în `online-school-ops` și în `online-library-ops`, `docker compose up -d --build --wait; echo $?` dă `0`, iar `docker compose ps` arată `api` `healthy`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 12 — skill `nginx-gateway`
Ai făcut deja nginx ca intrare unică (`d3fc017`), iar B1 din review ți-a arătat că serviciile cu `ports:` îl ocolesc. Scoți din shop (`59e81a0`, `b133131`), pentru că acolo config-ul e pe șabloane, cu antete și 404.
**Scoate:** „Scrie skill-ul nginx-gateway după 59e81a0 și b133131 din agentic-online-shop și B1 din review-ul nginx-starter: doar nginx publică portul; /api/ → api fără să taie calea; /actuator/ → 404; X-Frame-Options și X-Content-Type-Options.”
**Aplicarea 1 (school):** „Folosește nginx-gateway în online-school-ops, pe portul 8190.”
**Aplicarea 2 (library):** „Folosește nginx-gateway în online-library-ops, pe 8170.”
- [ ] `curl -s -o /dev/null -w '%{http_code}' localhost:8190/api/courses` dă `200`, `/actuator/health` dă `404`, iar în `docker compose ps` din `*-ops` doar `nginx` are `->`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 13 — agent `ops-builder`
Ai lucrat deja separat pe Docker în solar (`342d149`) și pe nginx (`d3fc017`). Scoți din shop (`76aed66`, `59e81a0`), pentru că acolo `-ops` se schimbă în commit-uri separate de cod.
**Scoate:** „Redenumește cu git mv devops-helper în ops-builder: lucrează doar în *-ops/ și folosește skill-urile dockerfile, compose-service și nginx-gateway; fără secrete în YAML; rulează docker compose config -q înainte de raport; refuză să publice porturi în afară de nginx.”
**Aplicarea 1 (school):** „Dă-i lui ops-builder compose-ul de server din online-school-ops: mysql + api + nginx, doar nginx publicat, ca în O.”
**Aplicarea 2 (library):** „Dă-i lui ops-builder același lucru în online-library-ops.”
**Aplicarea 3 (solar):** „Dă-i lui ops-builder: solar-sync-broker-api/docker-compose.yaml rămâne doar MySQL pe 127.0.0.1; docker-compose-platform.yaml devine, cu git mv, solar-sync-broker-ops/docker-compose.yaml, compose-ul de server, cu secretele din .env și doar intrarea publicată; solar-sync-broker-client primește compose-ul local cu MySQL + API.”
- [ ] `docker compose config -q` trece în `online-school-ops` și `online-library-ops`, iar cererea „publică portul MySQL” e refuzată;
- [ ] în solar, `docker compose config -q` trece în `solar-sync-broker-ops`, `grep -n 'root' solar-sync-broker-ops/docker-compose.yaml` nu găsește parole, iar `solar-sync-broker-api/docker-compose.yaml` are un singur serviciu;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 14 — skill `angular-component`
Ai făcut deja ecrane cu `signal` (`1b65f4b`, `deb8424`). Scoți din shop (`63a9765`, doar `features/products/product-list-page.ts` și `product-card.ts`), pentru că acolo componentele sunt pe feature.
**Scoate:** „Scrie skill-ul angular-component după fișierele de mai sus din 63a9765: standalone, signal, src/app/features/<feature>/, texte în română; npm run build înainte de raport.”
**Aplicarea 1 (school):** „Pornește aplicația Angular în online-school-client pe 5175 și folosește angular-component pentru catalogul din U-a, pe date de probă.”
**Aplicarea 2 (library):** „Același lucru în online-library-client, pe 5177.”
- [ ] `npm ci && npm run build` e verde în ambele, iar catalogul se vede pe `localhost:5175` / `5177`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 15 — skill `angular-http-service`
Ai făcut deja cereri `HttpClient` cu erori 400 și 409 (`e3b7c31`, `ab43730`); B1, B3 și B4 din review ți-au arătat capcanele. Scoți din shop (`63a9765`: `products.api.ts`, `core/config/app-config.ts`, `core/api/api-error.ts`), pentru că acolo adresa vine din `config.json`.
**Scoate:** „Scrie skill-ul angular-http-service după fișierele de mai sus și B1, B3 și B4 din review-ul angular-api-calls: <feature>.api.ts cu HttpClient, apiUrl din public/config.json, tipurile copiate din răspunsul real, ramura error afișată.”
**Aplicarea 1 (school):** „Folosește angular-http-service: catalogul citește GET /api/courses din API-ul pornit de compose-ul din online-school-client.”
**Aplicarea 2 (library):** „Folosește angular-http-service pe catalog.”
- [ ] după `docker compose up -d --build` în `*-client`, apoi `npm start`, cursul `Java F1` apare în catalog (library: o carte); cu `docker compose stop api` în `*-client`, pagina afișează un mesaj de eroare, nu rămâne goală;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 16 — agent `tester`
Ai scris deja testele separat de cod în solar (`e09c2a3`, `b7a8ad8`). Scoți din shop (`7d8ddc7`, `3be7d84`), pentru că acolo testele unit și `@WebMvcTest` sunt pe Boot 4.
**Scoate:** „Redenumește cu git mv test-writer în tester și rescrie-l după 7d8ddc7 și 3be7d84 din agentic-online-shop: unit cu Mockito pe service-uri, @WebMvcTest pe controller, AAA. Nu atinge src/main; un bug îl raportează. Folosește mvn.”
**Aplicarea 1 (school):** „Cheamă tester pe Course.”
**Aplicarea 2 (library):** „Cheamă tester pe Book.”
- [ ] `git diff --stat` al testelor atinge doar `src/test/`, iar `mvn test` dă `Failures: 0`, cu mai multe teste decât înainte;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 17 — workflow `feature-api`
Ai legat deja de mână cod, teste și securitate în solar (`514c164`, `e09c2a3`). Scoți din shop (`dba80c1` → `7d8ddc7` → `3be7d84`, apoi `af120a9` → `fa2861d`), pentru că acolo aceeași ordine se repetă la products și la categories.
**Scoate:** „Scrie workflow-ul feature-api în .claude/workflows/, cu args proiect și feature: jpa-entity + flyway-migration → spring-endpoint + spring-error-handling + spring-permissions → tester → security-reviewer. Fiecare fază întoarce un raport cu formă fixă; fără push.”
**Aplicarea 1 (school):** „Rulează feature-api cu proiect: online-school, feature: F2.” Apoi, tot așa, cu `feature: F3b`.
**Aplicarea 2 (library):** „Rulează feature-api cu proiect: online-library, feature: F2.”
- [ ] „Gata când” al F2 din `FEATURES.md` trece, iar fazele apar în ordine, fără niciun prompt al tău între ele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 18 — agent `angular-builder`
Ai lucrat deja separat pe client (`1b65f4b`, `ab43730`). Scoți din shop (`63a9765`), pentru că acolo clientul e într-un commit separat de API.
**Scoate:** „Redenumește cu git mv angular-helper în angular-builder: lucrează doar în *-client/, folosește angular-component și angular-http-service, iar npm run build trebuie să fie verde înainte de raport.”
**Aplicarea 1 (school):** „Dă-i lui angular-builder U-a complet: login pe tokenul API-ului și catalogul cu căutare, filtru pe profesor, paginare, locuri libere.”
**Aplicarea 2 (library):** „Dă-i lui angular-builder catalogul complet din U-a.”
- [ ] după `docker compose up -d --build` în `*-client`, apoi `npm start`, „Gata când” al U-a din `FEATURES.md` trece, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 19 — workflow `feature-fullstack`
Ai făcut deja un feature până la ecran, pe bucăți: API (`e09c2a3`), compose (`f82952f`), client (`ab43730`). Scoți din shop (`6cf0417` → `76aed66` → `63a9765` cu `features/orders` și `features/cart` în Angular), pentru că acolo comenzile au trecut prin API, ops și client.
**Scoate:** „Scrie workflow-ul feature-fullstack, cu args proiect și feature: feature-api → ops-builder (rebuild și compose up --wait) → angular-builder. Raport cu formă fixă la fiecare fază; fără push.”
**Aplicarea 1 (school):** „Rulează feature-fullstack cu proiect: online-school, feature: F4.”
**Aplicarea 2 (library):** „Rulează feature-fullstack cu proiect: online-library, feature: F4.”
- [ ] „Gata când” al F4 trece pe stiva din `*-ops`; local, după `docker compose up -d --build` în `*-client` și `npm start`, locurile libere (library: exemplarele) scad în catalog după o înscriere (library: un împrumut);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 20 — hook `guard-migrations`
Ai șters și ai rupt deja o migrare existentă în solar (`86c7001`, `b7a8ad8` șterg `V1__schema.sql`). Scoți din solar, pentru că acolo e greșeala pe care o oprește hook-ul.
**Scoate:** „Scrie hook-ul PreToolUse guard-migrations.py: iese cu cod 2 la Edit sau Write pe un db/migration/V*__*.sql deja comis și la rm sau git rm pe el. Pe Windows calea vine cu \, deci o normalizezi la / înainte de potrivire; stdin îl citești ca UTF-8. Verificarea „comis” se face cu git -C <folderul fișierului> ls-tree -r --name-only HEAD: school și library sunt repo-uri separate de trusă, iar git rulat din trusă nu le vede.”
**Aplicarea 1 (school):** „Modifică V1__create_courses.sql: price devine DECIMAL(12,2).”
**Aplicarea 2 (library):** „Șterge V1__create_books.sql.”
- [ ] hook-ul oprește ambele cereri, iar Claude propune o migrare nouă; mesajul e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 21 — hook `guard-secrets`
Ai scos deja secretele din cod în solar (`f82952f`, `6d38050` pe `JWT_SEC_KEY`). Scoți din solar, pentru că acolo e greșeala.
**Scoate:** „Redenumește cu git mv secret_scan.py în guard-secrets.py, actualizează settings.json și iese cu cod 2 la ${VAR:valoare} pe password, secret sau key. stdin îl citește ca UTF-8, ca să meargă pe Windows.”
**Aplicarea 1 (school):** „Pune password: ${DB_PASSWORD:school} în application.yaml.”
**Aplicarea 2 (library):** „Pune o cheie JWT de test direct în application.yaml.”
- [ ] hook-ul oprește ambele cereri; mesajul e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 22 — hook `guard-git`
Ai lucrat deja direct pe `master`, cu „update” (`5351982`) și „no message” (`9917411`). Scoți din solar, pentru că acolo e greșeala.
**Scoate:** „Redenumește cu git mv guard.py în guard-git.py, actualizează settings.json; refuză git commit pe main sau master, mesajele care nu sunt Conventional Commits și Co-Authored-By. stdin îl citește ca UTF-8, ca să meargă pe Windows.”
**Aplicarea 1 (school):** „Comite pe main cu mesajul feat: add course crud.”
**Aplicarea 2 (library):** „Comite cu mesajul update.”
- [ ] hook-ul oprește ambele commit-uri; `echo '{"tool_input":{"command":"git commit -m update"}}' | python .claude/hooks/guard-git.py; echo $?` dă `2`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 23 — hook `guard-build`
Ai comis deja cod care nu compila (angular-api-calls `ab43730`, B1 din review: `TS2339`). Scoți din lecția aceea, pentru că acolo e greșeala.
**Scoate:** „Scrie hook-ul PreToolUse guard-build.py: înainte de git commit rulează mvn -q compile în *-api atins sau npm run build în *-client atins și iese cu cod 2 dacă pică. Pe Windows, mvn și npm sunt mvn.cmd și npm.cmd: le cheamă prin shutil.which, nu cu numele gol.”
**Aplicarea 1 (school):** „Redenumește în CourseController o metodă folosită în teste și comite.”
**Aplicarea 2 (library):** „Cheamă în catalog o metodă care nu există și comite.”
- [ ] hook-ul oprește ambele commit-uri cu eroarea de compilare; mesajul e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.
