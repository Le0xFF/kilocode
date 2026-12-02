# Upstream sync — procedura completa (`origin/main` → `leocode`)

Procedura di riferimento per ogni sync del fork offline verso upstream. È la fonte operativa usata da tutti gli step del piano (`.kilo/plans/…-leocode-upstream-sync-plan.md`) e dalla skill `.kilo/skills/upstream-sync/SKILL.md`; i vincoli strutturali sono in `PRUNE-NOTES.md`.

**Baseline corrente del fork: v7.8.40** (sync 2026-11-28, window v7.8.28 → v7.8.40 in 7 slice S9–S15 con S13 diviso in S13a/S13b; tag di rollback `pre-sync-20261128`, cold backup bundle+tarball in `/tmp/kilo/backup-20261128/` mantenuto intatto per tutte le slice; la rimozione da `/tmp` è l'ultima azione del close-out S16 e avviene solo se tutti i task di verifica sono verdi, altrimenti resta in `/tmp` e la ragione va nel report). Il sync precedente era v7.8.27 (2026-11-07, tag `pre-sync-20261107`).

## Pre-condizioni

| Condizione | Verifica |
|---|---|
| Branch corrente | `git branch --show-current` deve restituire `leocode` (o essere su un worktree di `leocode`). Il ramo `main` locale esiste già nel repo. |
| Remote | Solo `origin` = https://github.com/Kilo-Org/kilocode/ (`git remote -v`). Nessun altro remote: non c'è più un `upstream` separato. |
| Bun | System bun (`~/.bun/bin/bun`). Se `command -v bun` non trova nulla, eseguire prima `source ~/.bashrc` nello stesso shell. Mai usare podman/contenitori per il tooling. |
| Albero pulito | `git status` senza modifiche non committate (il merge si fa su HEAD). I file di lavoro vanno in `/tmp`, non committati. |
| Postinstall | `bun install` esegue `script/setup-git.ts` che imposta `merge.conflictStyle=zdiff3` a livello repo (conflitti con sezione base `|||||||` leggibile); se hai sovrascritto `merge.conflictStyle` nella config utente, quella di repo ha comunque precedenza. |

## Comandi esatti

```bash
# 1. Aggiornare main locale da origin
git fetch origin
git switch main && git pull --ff-only origin main && git switch leocode

# 2. Tag di backup sul HEAD pre-merge di leocode
git tag -f pre-sync-$(date +%Y%m%d)

# 3. Dry-run: elenco ESATTO dei conflitti senza toccare l'albero
#    (può richiedere esecuzione fuori sandbox; salvare output + tree OID)
git merge-tree --write-tree --name-only $(git rev-parse main) leocode > /tmp/conflicts.txt   # riga 1 = OID della tree risultante, resto = path in conflitto (unici)

# 4. Merge reale
git merge main

# 5. Riconciliazione dipendenze (lockfile take-theirs ridotto alla workspace list esplicita)
bun install

# 6. Risolvere i conflitti secondo la matrice qui sotto (marker kilocode_change vincenti)

# 7. Rigenerazione SDK/OpenAPI + snapshot modelli (solo se la superficie server è cambiata;
#    script/generate.ts rigenera packages/sdk/js e packages/sdk/openapi.json, e preferisce lo
#    snapshot committo models-dev.local.json rispetto al fetch da models.dev)
bun run script/generate.ts

# 8. Check (da root)
bun turbo typecheck
bun run lint
bun run script/check-workflows.ts
bun test packages/script/tests/check-kilocode-duplication.test.ts   # se presente post-merge (nuovo guard portato dal merge)

# 9. Test estensione (MAI `bun test` da root: lo script di root esce con codice 1)
cd packages/kilo-vscode && bun run test:unit
```

Il gate finale di packaging è `bun run compile` da `packages/kilo-vscode/` (prepare:cli-binary + prepare:sdk + bundle) seguito da `bun run package:vsix`, che si auto-verifica su `dist/node_modules` (runtime playwright) prima del pack; da eseguire quando il sync tocca SDK, bundle o packaging.

**Deviazione merge-on-tag-SHA (dal sync v7.8.27, 2026-11-07)**: quando il piano fissa un tag upstream stabile come target (es. `v7.8.27`) e vieta di mergeare la punta di `origin/main` (avanzata oltre il tag), i passi 1/3/4 sopra si eseguiscono sugli **SHA dei tag** (e sugli SHA intermedi degli under-slice) al posto di `main`/`origin/main`: `git fetch origin --tags` (senza muovere `refs/heads/main`), dry-run `git merge-tree --write-tree --name-only <tag-SHA> leocode`, `git merge <tag-SHA>`. Il resto della procedura (zdiff3, `bun install`, `generate.ts`, guard, test, smoke, close-out) resta invariato, e il gate di completezza diventa `git rev-list --count leocode..<tag>` == 0.

Approccio alla risoluzione: risolvere conflitto per conflitto seguendo la matrice take-ours/take-theirs; dove la matrice tace, la porzione marcata `kilocode_change` vince e, in assenza di marker, preferire la versione che mantiene l'applicazione offline. Non fare refactoring extra durante la risoluzione.

### Matrice invarianti I1–I19 e verifica post-merge

Ogni invariante va ri-verificata con grep dopo il merge (i path sono relativi a root):

| # | Invariante | Verifica post-merge |
|---|---|---|
| I1 | `KILO_DISABLE_MODELS_FETCH=true` iniettata allo spawn del backend; flag dichiarata in `packages/core/src/flag/flag.ts` e gate in `core/src/models-dev.ts` | `grep -n 'KILO_DISABLE_MODELS_FETCH' packages/kilo-vscode/src/services/cli-backend/server-manager.ts` — deve mostrare l'iniezione in `resolveManagedServerEnv` (il guard matcha sul codice con i commenti rimossi) |
| I2 | Probe azzerate: `const urls = []` in `session/network.ts` + early-return `"retry"` in `handleOffline` (`kilocode/session/processor.ts`) — senza questa coppia una ECONNREFUSED parcheggia la sessione in offline permanente | `grep -n 'const urls = \[\]' packages/opencode/src/session/network.ts` e `grep -n '"retry"' packages/opencode/src/kilocode/session/processor.ts` (il guard matcha sul codice con i commenti rimossi) |
| I3 | Catalog cut: `LOCAL_PROVIDER_IDS` (lmstudio, atomic-chat, privatemode-ai, anaconda-desktop) via `inLocalSurface(id, configuredIds)`; snapshot committo `packages/opencode/models-dev.local.json` preferito dal fetch (`local-providers.ts` vive in `src/kilocode/` dopo il rename upstream v7.7.4 — stesso path usato dal guard `check-offline-invariants.ts`) | `grep -rn 'LOCAL_PROVIDER_IDS\|inLocalSurface' packages/opencode/src/kilocode/local-providers.ts packages/opencode/src/provider/provider.ts packages/opencode/src/provider/models.ts packages/opencode/src/server/routes/instance/httpapi/handlers/provider.ts packages/opencode/src/cli/cmd/providers.ts packages/opencode/src/cli/cmd/github.handler.ts` e `grep -n 'models-dev.local.json' packages/opencode/script/generate.ts` (il guard matcha sul codice con i commenti rimossi) |
| I4 | Route `/media-local/*` registrate: import `MediaLocalApi` + `.addHttpApi(MediaLocalApi)` in `server/routes/instance/httpapi/api.ts`; group/handler sotto `src/kilocode/media-local/` e `src/kilocode/server/httpapi/handlers/media-local.ts` | `grep -n 'MediaLocalApi' packages/opencode/src/server/routes/instance/httpapi/api.ts` (due hit attese: import + registrazione; il guard matcha sul codice con i commenti rimossi) |
| I5 | Env sanificate allo spawn: strip prefissi `OTEL_`, `BUN_`, `NODE_OPTIONS`, provider API-key, prefissi `AWS_`/`VERTEX_`; le 8 proxy var standard NON sono strip (eredità dallo shell, gestite da `buildProxyEnv` — vedi I14); nessun marker in quel file ⇒ re-applicazione manuale se upstream tocca `server-manager.ts` | `grep -n "startsWith(\"OTEL_\")\|startsWith(\"BUN_\")\|\"NODE_OPTIONS\"" packages/kilo-vscode/src/services/cli-backend/server-manager.ts`; lo strip esteso (16 provider API-key, `AWS_`/`VERTEX_`) e l'assenza di strip delle 8 proxy keys sono verificati da I14 (il guard matcha sul codice con i commenti rimossi: un commento che elenca gli strip non può soddisfare il check) |
| I6 | Workspace list **esplicita** a 22 voci nel root `package.json` (mai globs); 22 `patchedDependencies`; `test` rifiuta l'execution da root | `bun -e 'console.log(require("./package.json").workspaces.packages.length)'` deve stampare `22`; `grep -c '"packages/\*"' package.json` deve dare `0` |
| I7 | Dir assenti: `kilo-gateway`, `kilo-telemetry` (+ jetbrains, docs, console, web-ui, sdk-next, session-ui, storybook, client, httpapi-codegen); zero import live di `@kilocode/kilo-gateway` in `*.ts` | `ls packages/kilo-gateway packages/kilo-telemetry` deve fallire; `grep -rln '@kilocode/kilo-gateway' packages --include='*.ts'` deve restituire solo commenti/stringhe, mai import operativi (il guard rimuove i commenti prima del match, così un commento non può falsare il check di assenza) |
| I8 | Superfici rimosse dall'estensione: `src/kiloclaw/**`, `RemoteStatusService.ts`, `MarketplacePanelProvider.ts`, `services/autocomplete/**` (gateway FIM), device-flow auth, cloud sessions, notifications | `ls packages/kilo-vscode/src/kiloclaw packages/kilo-vscode/src/RemoteStatusService.ts packages/kilo-vscode/src/MarketplacePanelProvider.ts packages/kilo-vscode/src/services/autocomplete` deve fallire (keep-deleted anche se upstream li modifica) |
| I9 | Locale i18n: 4 alberi (kilo-i18n, webview src, agent-manager, ui) tagliati sulle chiavi online | `bun test tests/unit/i18n-unused-keys.test.ts` da `packages/kilo-vscode/`; audit delle chiavi nuove upstream referenziate dal codice integrato. Il guard `check-offline-invariants.ts` verifica l'insieme automatizzabile più forte (esistenza degli alberi + di ogni `en.ts` e della test); il taglio per-chiave resta delegato alla test stessa |
| I10 | Guard CI: 11 workflow allowlistati in `script/check-workflows.ts` (dall'ultimo sync incluso `validate-cli-smoke.yml`); guard duplication `script/check-kilocode-duplication.ts` + allowlist portati dal merge | `bun run script/check-workflows.ts` da root (exit 0); presenza di `script/check-kilocode-duplication.ts` e della sua allowlist post-merge |
| I11 | VSIX self-sufficiente: `script/pack-vsix.ts` asserisce pre-pack (via `listFiles`) che il payload contiene `dist/node_modules/{playwright-core,chromium-bidi(+nested)}` e le licenze playwright (`.vscodeignore` mantiene `!dist/**`); perdita del runtime = build failure, crash offline `Cannot find module 'playwright-core'` all'attivazione. Guardato da `tests/unit/vsix-packaging.test.ts` e da `check:offline` (I11) | `bun run package:vsix [linux\|win32]` da `packages/kilo-vscode/` completa con l'auto-verifica del payload (il guard matcha `pack-vsix.ts` sul codice con i commenti rimossi); `bun run check:offline` 18/18 |
| I12 | Floor VS Code/VSCodium: l'estensione deve restare installabile su **VS Code / VSCodium 1.140** o superiore (`engines.vscode` = `^1.140.0`, `@types/vscode` allineata). Durante la risoluzione conflitti rifiutare/neutralizzare ogni cambio che modifichi il floor (alzamento oltre 1.140 o abbassamento sotto) o adotti API `vscode` non disponibili sotto il floor; se l'upstream alza il proprio floor, mantenere 1.140 e documentare/riportare l'incompatibilità (mai accettarla silenziosamente). Motivazione (floor rialzato il 2026-12-02 con approvazione utente): i host < VS Code 1.137 / < VSCodium 1.140 trattano come fatali i fallimenti transitori del service worker webview (microsoft/vscode#125993) e lasciano i pannelli Kilo vuoti; la fix di self-heal (microsoft/vscode#333833: retry + reload del webview) è in VS Code 1.137 / VSCodium 1.140.06880 | Dopo il merge `grep -n '"vscode": "\^1.140.0"' packages/kilo-vscode/package.json` e `grep -n '"@types/vscode": "\^1.140.0"' packages/kilo-vscode/package.json` devono entrambi risaltire hit; il floor è guardato da `check:offline` (I12) |
| I13 | Marketplace azzerato: `kilocode/marketplace/api.ts` senza `fetch(` né endpoint `api.kilo` quotati (i 4 catalog fetch restituiscono liste vuote — è la superficie live rimasta verde per 20 slice nel sync v7.8.17); `marketplace/skill-archive.ts` con l'errore fail-fast offline sul download remoto delle skill | `grep -n 'fetch(\|api\.kilo' packages/opencode/src/kilocode/marketplace/api.ts` deve dare 0 hit sulle righe di codice (il guard ignora i commenti che citano l'host vecchio); `grep -n 'marketplace remote skill download is disabled in the offline fork' packages/opencode/src/kilocode/marketplace/skill-archive.ts` deve risaltare l'hit |
| I14 | Env contract allo spawn (estensione di I5): i 16 provider API-key noti e i prefissi `AWS_`/`VERTEX_` sono strip in `resolveManagedServerEnv`; le 8 proxy var standard (`HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` + lowercase, `NO_PROXY`/`no_proxy`) NON sono strip — restano ereditate dallo shell e sono gestite da `buildProxyEnv` (override con `http.proxy`, azzeramento completo con `http.proxySupport: "off"`). Mai reintrodurre uno strip delle proxy keys: romperebbe i setup con proxy solo a livello shell | `grep -n '"ANTHROPIC_API_KEY"\|"GITHUB_TOKEN"\|"AWS_"\|"VERTEX_"' packages/kilo-vscode/src/services/cli-backend/server-manager.ts` deve dare hit (strip credenziali attivi) E `grep -n '"HTTP_PROXY"\|"HTTPS_PROXY"\|"ALL_PROXY"\|"http_proxy"\|"https_proxy"\|"all_proxy"\|"NO_PROXY"\|"no_proxy"' packages/kilo-vscode/src/services/cli-backend/server-manager.ts` deve essere vuoto (nessuna proxy key come chiave quotata: `buildProxyEnv` le imposta via property access) — il guard verifica entrambi i lati sul testo con i commenti rimossi |
| I15 | Orfani keep-deleted assenti: `opencode/src/{lsp,share,account,kilo-sessions,session-hosting}/`, `opencode/src/mcp/auth-telemetry.ts`, `opencode/src/kilocode/{claw,console,event-service}/` — superfici upstream rimosse dal fork (qualcuna non esisteva nemmeno su questo ramo; la posizione corretta è quella indicata); se upstream le tocca, mantenere la cancellazione e pulire gli import residui | `ls packages/opencode/src/lsp packages/opencode/src/share packages/opencode/src/account packages/opencode/src/kilo-sessions packages/opencode/src/session-hosting packages/opencode/src/mcp/auth-telemetry.ts packages/opencode/src/kilocode/claw packages/opencode/src/kilocode/console packages/opencode/src/kilocode/event-service` deve fallire |
| I16 | Auto-update assente: nessuna route string `"/global/upgrade"` e nessun endpoint/handler `upgrade` registrati in `opencode/src/server` e `opencode/src/kilocode/server` (i commenti `kilocode_change` che annotano la rimozione restano; la CLI manuale `kilo upgrade` resta) | `grep -rn '"/global/upgrade"\|HttpApiEndpoint\.\w*("upgrade"\|\.handle(Raw)?("upgrade"' packages/opencode/src/server packages/opencode/src/kilocode/server --include='*.ts'` deve essere vuoto |
| I17 | Egress automatici bloccati: `agent-manager/project/avatar.ts` senza `fetch(` né `github.com` (avatar solo da cache, altrimenti letter tile); la riga CSP `img-src` di `webview-html-utils.ts` concede solo l'origine webview + `data:` (nessun `https:`); il setting `kilo-code.new.agentManager.prStatusPolling` ha default `false`; `core/src/ripgrep/binary.ts` senza `github.com`/`HttpClientRequest` (risoluzione `KILO_RIPGREP`/system/bundled, on-demand download disabilitato) | `grep -n 'fetch(\|github.com' packages/kilo-vscode/src/agent-manager/project/avatar.ts` deve essere vuoto; `grep -n 'img-src' packages/kilo-vscode/src/webview-html-utils.ts` senza `https:`; `grep -n -A2 '"kilo-code.new.agentManager.prStatusPolling"' packages/kilo-vscode/package.json` con `"default": false`; `grep -n 'github.com\|HttpClientRequest' packages/core/src/ripgrep/binary.ts` deve essere vuoto |
| I18 | Short-circuit probe cablato: `SessionNetwork` espone `hasProbes()` e `kilocode/session/processor.ts` short-circuita su di essa (immediato `"retry"` quando non ci sono host di probe); senza questo wiring un `urls` non vuoto riattiverebbe i probe live anche se l'azzeramento I2 fosse riapplicato | `grep -n 'hasProbes' packages/opencode/src/session/network.ts packages/opencode/src/kilocode/session/processor.ts` deve risaltare definizione e short-circuit |
| I19 | Telemetria permanentemente disabilitata e rimossa (hard requirement; approccio solo-guard rifiutato): nessuna referenza live a `KILO_TELEMETRY_LEVEL` nel codice di produzione (test/fixture esclusi); la superficie preference (riga UI + handler `setTelemetryLevel` / message `telemetryLevelResult`) assente dall'estensione; la superficie HTTP telemetry (`groups/telemetry.ts` + `handlers/telemetry.ts`, route `/telemetry/capture`, `/telemetry/setEnabled`, `/telemetry/level`) resta keep-deleted e lo SDK rigenerato non espone le route; `experimental.openTelemetry` è pinna a `false` (default nel config decoding) e nessun codice fork la setta a `true` | `grep -rn "KILO_TELEMETRY_LEVEL" packages/opencode/src packages/kilo-vscode/src` senza hit in produzione (solo test/fixture); `ls packages/opencode/src/kilocode/server/httpapi/groups/telemetry.ts packages/opencode/src/kilocode/server/httpapi/handlers/telemetry.ts` deve fallire; `grep -n "openTelemetry" packages/core/src/v1/config/config.ts` con default `succeed(false)`. Il guard `check:offline` (19/19) verifica tutto sul testo con i commenti rimossi (un commento non può falsare il check) |

### Tabella take-ours / take-theirs per categoria

| Categoria | Decisione | Note |
|---|---|---|
| Dir pruned (jetbrains, docs, console, web-ui, sdk-next, session-ui, storybook, client, httpapi-codegen, `extensions/zed`, `kilo-e2e`); eccezione `kilo-docs`: toglie dalla workspace list ma **resta su disco** come baseline store visual (`public/img/screenshot-tests/kilo-vscode/`, vedi casi limite) | take-ours (resteranno cancellate; `kilo-docs` escluso dal `git rm` in blocco) | Accept our deletion: `git rm` i file aggiunti/modificati da loro sotto quei path, salvo la tree delle baseline di `kilo-docs`. `extensions/zed` (il fork spedisce solo VS Code) e `kilo-e2e` (non fa parte del fork) sono stati ratificati come keep-deleted nel sync v7.8.28 (S9, 2026-11-28) |
| Nuovo file upstream sotto `packages/kilo-gateway/**` (es. `src/claw/*`, `src/event-service/client.ts`) | take-ours (cancellare) | Il gateway non può ricomparire |
| `packages/sdk/js/**` gen + `packages/sdk/openapi.json`; `core/src/database/migration.gen.ts` + `schema.gen.ts`; snapshot `test/tool/__snapshots__/*` | take-theirs provvisorio | Vengono rigenerati da `bun run script/generate.ts` dallo stato post-merge |
| Locale i18n (4 alberi, ~92 file) | take-ours | Poi audit: importare SOLO le chiavi nuove upstream realmente referenziate dal codice integrato |
| Root `package.json` | Unione | Workspace list esplicita nostra (22 voci, mai `packages/*`), version bump, script `check:duplication` di upstream; `script/check-kilocode-duplication.ts` + `kilocode-duplication-allowlist.json` vengono presi da theirs |
| `bun.lock` | take-theirs come base | Riconciliato da `bun install` contro la workspace list esplicita |
| `AGENTS.md` root | Unione manuale | Preservare la sezione pruned/offline di leocode |
| `.github/workflows/*.yml` modificati (test.yml, smoke-test.yml, …) | take-theirs | Verificare che i path trigger restino validi col set pruned; l'allowlist di `script/check-workflows.ts` non richiede aggiornamenti se l'inventario workflow non cambia |
| `.changeset/*.md` nuovi | Cancellare | La toolchain changeset è rimossa |
| `opencode/src/provider/**` + `local-providers.ts` (dopo v7.7.4 rinominata in `src/kilocode/local-providers.ts`) + `models-dev.local.json` | Marker vincenti (I3) | Integrare gli hunks ortogonali di theirs (fix request headers, eventuale nuovo `catalog.ts` adattato alla superficie locale) |
| `opencode/src/session/**` | Marker vincenti per I2/I3 | Integrare drain/fork/status/compaction/question di theirs |
| `opencode/src/server/routes/instance/httpapi/**` + `kilocode/server/httpapi/**` | Integrare | Gruppi/handler nuovi (migrate, session-resume); keep-deleted `groups/kilo-gateway.ts` + handler correlati; mantenere la registrazione `MediaLocalApi` (I4) |
| `opencode/src/kilo-sessions/**` + test correlati | keep-deleted | Reintrodurrebbe la superficie mobile/remote (I7) |
| `opencode/src/kilocode/{claw,event-service}/**` | keep-deleted | Già rimossi; pulire import residui in `tool/registry.ts` |
| `kilo-vscode/src/services/cli-backend/server-manager.ts` | take-theirs + RE-APPLICARE `resolveManagedServerEnv` (I1/I5/I14) | Copiare la funzione da `git show <tag-pre-sync>:packages/kilo-vscode/src/services/cli-backend/server-manager.ts` — la copia deve preservare l'eredità delle 8 proxy var (nessuno strip; I14) e `buildProxyEnv` intatto |
| `kilo-vscode/src/agent-manager/**` | Integrare | Feature nuove (base-update, PR comments, terminal activity, intro screen); unione manuale dove entrambi riscrivono lo stesso blocco |
| `kilo-vscode/src/kilo-provider/**` + `KiloProvider.ts` + `extension.ts` | Integrare + riapplicare rimozioni offline | Keep-deleted `handlers/cloud-session.ts`, `src/kiloclaw/**`, `RemoteStatusService.ts`, `MarketplacePanelProvider.ts`, `services/autocomplete/**`; pulire union/case/import |
| `kilo-vscode/src/services/telemetry/**` (tipi/eventi/modulo telemetry upstream) | keep-deleted | Tutta la telemetria è rimossa dal fork (decisione utente): se upstream modifica o ri-aggiunge `types.ts` o moduli di telemetria, mantenere la cancellazione; resta solo lo stub no-op `services/telemetry/index.ts` (`TelemetryProxy`) del fork, che preserva i call-site senza alcuna attività di rete (ratificato in S9, 2026-11-28) |
| `kilo-vscode/src/services/browser-automation/**` | take-theirs | Feature nuova, setting sperimentale off di default |
| `kilo-vscode/src/legacy-migration/**` | take-theirs (accept deletion di `migration-service.ts`, `native-mode-defaults.ts`, `provider-mapping.ts` e relativo test) | Adattare i riferimenti residui nostri (`handlers/migration.ts`, `legacy-types.ts`, `MigrationWizard.tsx`) |
| `kilo-vscode/package.json` | Unione | Command `updateFromBase`, setting browserAutomation, flip `terminalButtonDestination`; deps browser (`playwright-core`, `chromium-bidi`, `ws`, `@types/ws`) da theirs; rimuovere ciò che il fork ha tolto; MAI modificare il floor `engines.vscode`/`@types/vscode` rispetto a `^1.140.0` (I12); identità fork keep-ours (`name` `kilo-code-offline`, extensionId `kilocode.kilo-code-offline`) — mai riallineare a `kilo-code` |
| `kilo-vscode/esbuild.js` | take-theirs | Bundle browser |
| `kilo-ui/**`, `core/**`, `kilo-indexing/**`, `tui/**`, `schema/**`, altri shared | take-theirs | Salvo i pochi file toccati dai marker offline |

### Casi limite

| Caso | Gestione |
|---|---|
| Delete/modify su `kilo-vscode/src/legacy-migration/**` | Noi abbiamo cancellato i file, upstream li ha modificati: accettare la cancellazione (`git rm`) e adattare i riferimenti residui nostri |
| Delete/modify su `kilo-vscode/src/services/browser-automation-service*` | Take-theirs: è superficie nuova upstream (setting sperimentale off di default) |
| Add/add su file nuovi under dir pruned (es. `packages/kilo-jetbrains/**`, `packages/docs/**`) | Accettare la nostra cancellazione: `git rm` il file; la dir pruned non rientra nella workspace list |
| Rename+modify (es. rinominati upstream tipo `kilo-sessions` → …) | Verificare `git status` per "deleted by us/them" e decidere nominalmente: keep-deleted se reintroduce superficie online, integrare se ortogonale all'offline |
| `packages/kilo-docs/` come subtree live di `leocode` (2026-09-26): la sua tree `public/img/screenshot-tests/kilo-vscode/` è lo store di baseline visual **trattato** (referenziato da `snapshotPathTemplate` in `packages/kilo-vscode/playwright.config.ts`); `test-fixtures/` e le regole LFS affini **non** esistono nel fork — gli store sono plain git blobs | Mai `git rm` in blocco o "pulire" `packages/kilo-docs/` durante un slice: si orfana lo store delle visual baselines e i guard/CI del fork (incidente S3 del sync 2026-09-26). La rigenerazione dei baseline avviene **una sola volta al close-out**, e il delta va revisionato e committato lì; i PNG che arrivano come LFS-pointer si rigenerano, mai editati a mano. PNG orfani pre-sinc (store senza story corrispondente, es. `visual-regression/marketplace/*` — superficie keep-deleted I8) si rimuovono — manualmente o dallo sweep CI "Remove stale baselines for deleted stories" di `visual-regression.yml` — per la decisione 2026-10-24 (i 3 LFS-pointer `visual-regression/marketplace/*` rimossi in `dbcbd905`); resta valido solo il divieto di `git rm` in blocco su `packages/kilo-docs/` a metà slice (incidente S3) |

### Casi limite emersi nel sync v7.8.1 → v7.8.17 (2026-10-24)

| Caso | Gestione |
|---|---|
| Storia non lineare e merge-heavy: il sotto-taglio a passo di N commit first-parent taglia fuori commit laterali | Slicing sul **conteggio full-DAG** (`git rev-list --count`), non first-parent: ogni boundary deve integrare anche i commit dei merge side, altrimenti restano commit non integrati e il gate `leocode..v7.8.17 == 0` fallisce |
| Upstream ora porta marker `kilocode_change` nei file shared (il fork li usa dal 2026-09, upstream ha adottato la convenzione nel frattempo) | Nei file shared i marker di **entrambi** i lati vanno trattati come vincenti rispetto a loro: in caso di conflitto tra porzioni entrambe marcate, il tie-break è la versione che mantiene l'app offline (non "la loro porzione marcata") |
| I3 stub `Failure` in `cloud-auth.ts` | La forma dello stub resta `{ kind, status? }`: le modifiche upstream che cambiano la forma dell'oggetto `Failure` vanno adattate allo stub, non allo stub la forma upstream (il guard `check:offline` asserta la forma) |
| `vertexOptions` in `cloud-auth.ts` + call-site in `provider.ts` | `vertexOptions` è provider-agnostic nel fork (no branch `vertex`-only); la call-site in `provider.ts` resta byte-identica alla versione fork: se upstream riscrive il blocco, riapplicare la versione fork e integrare solo gli hunks ortogonali |
| Auto-routing / custom router upstream | Rifiutato: `cli/cmd/auto.ts`, `KiloCustomRouter` e superficie correlata restano assenti (keep-deleted); mai riadottare il routing verso `ai-gateway.kilo.ai` |
| Orfani keep-deleted ri-apparsi da upstream | `session-hosting/**` e `mcp/auth-telemetry.ts`: se upstream li tocca, mantenere la cancellazione del fork e pulire gli import residui (`tool/registry.ts` e affini) |
| `model-selector-lifecycle.test.ts` | I test upstream presupponevano la superficie online (picker gateway); le adattazioni offline del fork vanno **ri-applicate a ogni slice** che tocca il file |
| I10 allowlist | Dall'ultimo sync l'allowlist è a **11** workflow (aggiunto `validate-cli-smoke.yml`, offline-compatible); aggiornare il conteggio in `PRUNE-NOTES.md`/`AGENTS.md` se cambia |
| `check-kilocode-change` | Il guard (marker banditi in `packages/kilo-vscode/` e `packages/kilo-ui/`) era rimasto red da un merge: i commenti informativi `kilocode_change` nel package dell'estensione si riformulano togliendo il token letterale mantenendo il contesto; dal close-out 2026-10-24 il guard è verde |
| `packageManager` = bun 1.4.4 (upstream) vs bun di sistema | La metadata `packageManager` resta quella di upstream (1.4.4) senza installazioni alternative: il bun di sistema è ora 1.4.4 (allineato al pin upstream), quindi gate e build girano sul medesimo runtime; i runtime CLI spediti nei VSIX sono stati ricompilati su bun 1.4.4. Nota per future rebuild: la fix della CA-store eMudhra esiste solo in runtime bun ≥ 1.4.4 — chi ricostruisce i binary CLI per l'uso offline con CA non standard deve usare un runtime ≥ 1.4.4 |

### Casi limite emersi nel sync v7.8.17 → v7.8.27 (2026-11-07)

| Caso | Gestione |
|---|---|
| Merge su tag SHA invece che sulla punta di `origin/main` (deviazione di piano) | `origin/main` era oltre v7.8.27 e non va mergeato: i merge passano sugli SHA dei tag (v7.8.18…v7.8.27) e sugli under-SHA intermedi; gate finale `git rev-list --count leocode..v7.8.27` == 0; `refs/heads/main` locale resta immosso |
| Storia non lineare in criss-cross (tag v7.8.21–v7.8.23 tagliati da release branch indietro rispetto a main) | Span "delete-then-re-add": git può risolvere **silenziosamente**, senza alcun marker di conflitto, sia i keep-deleted sia i file da preservare → dopo ogni batch ri-verificare con `git diff --name-status` che i file keep-ours del fork (es. `publish.ts`, `tool-start.ts`, `MessageList.tsx`) non siano spariti e che i keep-deleted restino assenti |
| `opencode/script/publish.ts` (S7b): hunk con dial-out verso il Docker registry (`ghcr.io/kilo-org/kilocode` buildx push) | **keep-ours**: la versione pre-sync del fork conteneva già la riga con marker `kilocode_change` (superficie rifiutata); il path è inerte nel fork (packaging offline = `script/pack-vsix.ts`, mai publish.ts) |
| `@actions/*` devDeps (S7d) | adottati i bump `@actions/core` 3.0.1 + `@actions/github` 9.1.1 (già presenti nel fork, `packages/opencode/package.json`); rifiutati `@actions/artifact` e `@aws-sdk/client-s3` (assenti nel fork, toolchain publish pruned); adottate le root `overrides` undici per `@actions/http-client`/`@actions/github` |
| `dependency-submission.yml` (S7c add, S8 modify) | keep-deleted: presuppone `script/kilocode/sbom/` (pruned) + package jetbrains pruned; l'allowlist `check-workflows` resta a 11 |
| SDK gen + `openapi.json` con le route hosted (S1a/S3) | take-theirs provvisorio in ogni batch, poi `bun run script/generate.ts`: dopo i keep-deleted la rigenerazione sparisce lo snapshot delle superfici hosted |
| Playwright runtime 1.64.1 (S7c) | bump `playwright-core`/`@playwright/test` 1.57.0/1.59 → 1.64.1; assert di `script/pack-vsix.ts` + `tests/unit/vsix-packaging.test.ts` aggiornati se pinnano la versione; il runtime resta nel payload `dist/node_modules` (I11) — auto-verificato da `package:vsix` al close-out |
| Baseline PNG (S7c ×1 M, S7d ×8 A) | NON mergiate nelle slice: rigenerate una sola volta al close-out (questo sync: `readable-chat-420` + 8 `splash-*`, splash off-by-default → le baseline catturano gli stati che la suite renderizza); mai `git rm` in blocco su `packages/kilo-docs/` |

### Casi limite emersi nel sync v7.8.30 → v7.8.31 (2026-11-28, S11)

| Caso | Gestione |
|---|---|
| `#16342` core telemetry-level API: preference nel About tab + endpoint `/telemetry/*` + rigenerazione SDK | Neutralizzato come "assente per costruzione". Decisione: **endpoint rimosso (keep-deleted)**, non "kept-but-forced-off". Rimossi dalla estensione la riga UI della preference e i message handlers; il default `experimental.openTelemetry` è pinna a `false` (chiave inerte); il backend spawnato non riceve env di telemetria; il group `/telemetry/*` resta non registrato e la rigenerazione SDK sparisce le route telemetry. Nessuna path utente può abilitare la telemetria. Bloccato dall'invariante **I19** (aggiunta in questo sync a `script/check-offline-invariants.ts`: no `KILO_TELEMETRY_LEVEL` live in prod, no handler/route telemetry-level, `openTelemetry` pinna a `false`). Effetto su S12: `#16293` (endpoint core gemello) si risolve come "già fatto" — verificare, non ri-editare. |

### Casi limite emersi nel sync v7.8.28 → v7.8.40 (2026-11-28, S9–S15)

| Caso | Gestione |
|---|---|
| S13 troppo grande per una slice: il dry-run `git merge-tree --write-tree --name-only v7.8.36 leocode` dava 54 conflitti di contenuto | Split pianificato in **S13a** (SHA midpoint `0e6ad52d`) + **S13b** (`v7.8.36`); il midpoint passa 19/19 + test:unit prima di S13b. La regola di split (>~25 conflitti) è ora parte della checklist |
| Bulk `git checkout --theirs` su più file (incidente in S12, ricapitato in S14) | Il checkout-theirs in blocco aveva sovrascritto 6–7 manifest di dipendenze con i hard-cut del fork (I3/I7), riportando dipendenze online: caught via `bun install`/drop-check, ripristinati dai file del pre-sync tag. Regola: sui file shared con hard-cut mai bulk checkout — solo risoluzioni mirate hunk-per-hunk |
| S13b full-revert della superficie auth (user-ruled) + restore | La full-revert di S13b (auth/login wave #16556/#16564/#16488 keep-deleted come superficie pruned) ha fatto cadere anche fix ortogonali del fork: #16518/#16479 (auto-approve persistence + saved-rule removal UI) e #16519/#16487/#16515 (settings-save confirmations + session-dir resolution) → restore in commit separati (`1d7ceb0d37`, `3880d6b74c` con i fix di test) |
| Floor upstream alzato a `^1.105.1` + identità `kilo-code` (S13b) | Rifiutato per **I12** + identità fork: `packages/kilo-vscode/package.json` resta a `^1.103.0` / `kilo-code-offline`; il delta upstream sul package.json è tenuto alla versione corrente + bump di versione, floor/identità mai riallineate. Documentato, non "fixato" |
| `visual-regression.yml` **keep-ours** (deviazione, S13b) | Upstream l'ha rimosso (#16580) ma il fork lo mantiene: è nell'allowlist I10 di `script/check-workflows.ts` (11 file) e la fallback dei baseline visual al close-out (S16) passa da quella job |
| `ui-browser-tests.yml` (S13b) | keep-deleted (superficie upstream-only, non nel set del fork) |
| `modes-migrator` (S13b) | Graft del migrator upstream con la `OrganizationMode` locale del fork (la superficie organization è keep-deleted): la enum/mapping è adattata allo schema locale |
| devDep `@opencode-ai/script` in `packages/ui` (S14) | Aggiunto come devDependency: senza di esso il typecheck in clean-install falliva sugli import dello script package |
| #16637 split (S15) | `publish.yml` keep-deleted (toolchain publish pruned) / `smoke-test.yml` take-theirs; release commit `c0b44ac0b6` → versione 7.8.40 |
| Baseline `providers-load-failure-chromium-linux.png` (S13a) | `git rm` nel slice (baseline di una story nuova senza counterpart nel fork al momento); rigenerata una sola volta al close-out S16 insieme al resto del set |

## Rollback

Il tag `pre-sync-*` congela il HEAD di `leocode` prima del merge:

```bash
# Annulla il merge commit appena creato (lavoro non ancora riconciliato)
git merge --abort          # se il merge è ancora in corso

# Oppure, dopo aver commitato il merge risolto ma prima della riconciliazione funzionale:
git reset --hard pre-sync-YYYYMMDD
git tag -d pre-sync-YYYYMMDD    # opzionale, solo se si vuole ripartire da zero
```

Dopo un rollback completo, ripetere il dry-run `git merge-tree` per ri-verificare l'elenco conflitti prima di ritentare. Il tag non viene mai spinto; è locale.

## Definizione di sync completo

Un sync è completo quando:

- Gli step 0–8 del piano sono completati, ciascuno approvato dall'utente prima dello step successivo.
- Ogni step termina con codebase compilabile, eccetto lo step merge (step 2) la cui riconciliazione è completata nello step 5 — dipendenza esplicita a due step prevista dal piano.
- Le invarianti I1–I19 sono verificate una per una: `bun run check:offline` (guard `script/check-offline-invariants.ts`, traduzione programmatica dei grep della matrice sopra; riporta 19/19) deve uscire a 0, più lo smoke offline. La matrice resta la fonte; il guard ne automatizza l'assertion post-merge.
- Il target del sync è completamente integrato: `git rev-list --count leocode..<target>` == 0, dove `<target>` è il tag upstream di chiusura (es. `v7.8.27`) con la deviazione merge-on-tag-SHA sopra, oppure `origin/main` quando si mergea la punta.
- Nessuna funzionalità online è riattivata: gateway/claw/cloud/telemetry assenti da runtime e type surface; il marketplace è **probe-zeroed** — gli endpoint `/kilocode/marketplace` (list) e `/kilocode/marketplace/install` restano registrati per stabilità di forma ma non toccano mai la rete: il fetch del catalogo `api.kilo.ai` è azzerato in `packages/opencode/src/kilocode/marketplace/api.ts` (restituisce catalogo vuoto, stile I2) e il download remoto di skill (`marketplace/skill-archive.ts` → `stageSkill`) fallisce subito con un errore offline; l'installazione locale di MCP/agent/config resta.
- Test unit, guard CI (`check-workflows`, `check-forbidden-strings`, `check-kilo-generated-artifacts`, `check-md-table-padding`, `check-kilocode-duplication`, `check-offline-invariants`), `compile` e smoke offline sono verdi.
- I baseline visual regression non si mergiano per batch: vengono rigenerati una sola volta alla fine del sync (step di close-out), prima del gate finale di packaging.
- Documentazione coerente: questo file, la skill `.kilo/skills/upstream-sync/SKILL.md`, `AGENTS.md` (root), `PRUNE-NOTES.md`, `packages/kilo-vscode/CHANGELOG.md` aggiornati.