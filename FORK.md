# Fork notes

A private fork of craftdeck. Base: upstream **v0.8.4** (`1b1944a`, "chore: version 0.8.4"), branch `fork/0.8.4`.
Everything else is upstream as released.

## Commits on top of upstream

| Commit | What | Why |
|---|---|---|
| `0a6958e` `fix(bridge): register static services behind the proxy like dynamic ones` | The Velocity bridge registers every running service with `proxied=true` (Paper, Purpur, Folia, Fabric), dynamic or static. The decision is in the new class `ServiceSync` (no Velocity types, unit tested). | A static task that craftdeck creates itself was never registered: `syncServers()` skipped everything that is not dynamic, and craftdeck writes `velocity.toml` only for servers of the wizard. Players could not reach such a service at all. |
| `5adc294` `fix(send): craftdeck send reports an error when the proxy cannot send the player` | The panel asks the proxy bridge with the request `player.send` and waits for the answer (new `SendRequest` in the bridge, `player-send.ts` in the panel). | `send` answered `{"ok": true}` when the request was queued for the proxy – the proxy's result was dropped, so a send to an unknown target looked successful. |
| (the commit that adds this file) `docs/test: …` | `CHANGELOG.md` (section *Unreleased (Fork)*), this file, `test/scenario_static_proxy.py` | |
| `fix(panel): delete buttons of tracks and groups on the permissions page` | The two delete buttons on *Permissions* call `deleteGroup()` / `deleteTrack()` in the script, which ask with `confirm()` there. New test `test/unit/template-globals.ts`. | `confirm(…)` in a Vue template is compiled to `_ctx.confirm(…)` (the component, not `window`) and threw "confirm is not a function": the buttons did nothing. The test guards every template of the panel against this. |
| `feat(panel): remove a group from a track` | A × button on every group of a track on *Permissions → Tracks* (op `track.remove`, which the bridge and the CLI already had). | The panel could only append groups to a track; taking one out needed the CLI or `/lp` in game. |
| `feat(perms): change the order of a track` | New op `track.insert` (`position` 1 = lowest; a group in the track is moved) in the Velocity bridge (new class `TrackOps`, LuckPerms API only, unit tested with a fake track), buttons and *lowest*/*highest* marks on *Permissions → Tracks*, CLI `perms track <t> insert <g> <position>`. All track ops now push an update through LuckPerms' messaging (`saveTrack()` / `pushTracks()` in `Permissions`). | LuckPerms only appends to a track; the panel had no way to change the order, which decides what `promote`/`demote` do. Without the push, Paper services kept the old track until their next sync. |
| `fix(perms): report track changes that LuckPerms refuses` | `track.append` / `track.remove` go through `TrackOps.append()` / `remove()`, which turn `FAIL_ALREADY_HAS` / `FAIL_LACKS` (and every other failed `DataMutateResult`) into errors; `track.create` refuses an existing track. The panel reloads the tracks after a refused change. | The bridge answered "group appended"/"group removed" for changes LuckPerms had refused, so the panel showed success and an out-of-date track. |
| `fix(panel): show the groups of a track as a list` | *Permissions → Tracks*: one card per track, the groups below each other with the highest on top, ↑ / ↓ and a remove button per group (sends `track.insert` with the LuckPerms position, i.e. counted from the bottom). | The first version showed a track as a row of small badges with arrows inside them – hard to use. |

Not done on purpose: **separate port ranges for static services.** Static and dynamic services share the node's
`portRange`/`rconPortRange`, but the panel never gives out a port of a registered service (`usedPorts()` takes the
ports of all registered servers, listening ports and reserved ones). A static service only takes one port of the
dynamic range away; there is no collision. Not worth a fork change.

## Where the fork touches upstream files

New files (no merge conflicts expected):

- `bridge/velocity/src/main/java/dev/craftdeck/bridge/velocity/ServiceSync.java`
- `bridge/velocity/src/main/java/dev/craftdeck/bridge/velocity/SendRequest.java`
- `bridge/velocity/src/main/java/dev/craftdeck/bridge/velocity/TrackOps.java` (public, used by `Permissions`)
- `panel/server/utils/player-send.ts` (no imports, auto-imported by Nitro: `sendThroughProxies`, `PLAYER_SEND_OP`,
  types `ProxyAnswer`, `SendOutcome` – keep these names free)
- `test/unit/ServiceSyncTest.java`, `test/unit/SendRequestTest.java`, `test/unit/player-send.ts`,
  `test/scenario_static_proxy.py`, `test/unit/template-globals.ts`,
  `test/unit/TrackOpsTest.java`, `test/unit/cli-tracks.ts`, `FORK.md`

Changed upstream files (the places to look at when merging):

| File | Change |
|---|---|
| `bridge/velocity/.../VelocityBridge.java` | `syncServers()` uses `ServiceSync.plan(…)`; field `skipped` (log once); status table column *kind*; `msg(…)` package-private; `runtime.handle(SendRequest.OP, …)` in `onInit` |
| `bridge/velocity/.../Permissions.java` | `apply()`: the `track.*` cases (new `track.insert`; append/remove/insert through `TrackOps`; `track.create` refuses an existing track; save through `saveTrack()`, which pushes an update; `pushTracks()` after create/delete); helpers `saveTrack()` / `pushTracks()` before `modUser()` |
| `panel/cli/craftdeck.mjs` | `perms track`: `insert <g> <position>` (and the help line) |
| `docs/permissions.md` | one CLI example line (`track … insert`) |
| `panel/server/utils/sdk.ts` | `sendPlayer()` is async and returns `{ok, message, proxy}` via `coreRequest(…, 'player.send')` |
| `panel/server/api-routes/modules.ts` | `POST /players/:uuid/send`: 422 with the reason when not sent |
| `panel/server/api-routes/sdk.ts` | `POST /sdk/send`: `{ok, message}` from the answer |
| `panel/app/pages/permissions.vue` | delete buttons call `deleteGroup()` / `deleteTrack()` (functions at the end of the script); the *Tracks* tab is one card per track with its groups as a list, highest on top (the list is reversed in the template – positions sent are LuckPerms' own); `change()` reloads the overview in its `catch` for `track.*` ops |
| `panel/app/locales/messages.ts` | new keys of the fork in `perms`, each on its own line(s) before `newTrack:` (no upstream line is changed) |
| `CHANGELOG.md` | section *Unreleased (Fork)* above the upstream versions |

## Taking a new upstream release

1. With the upstream repository as remote `upstream` (`git remote add upstream <its GitHub URL>` once):
   `git fetch upstream --tags` and rebase the fork commits onto the release tag, one by one:
   `git rebase --onto <tag> 1b1944a fork/0.8.4` (or a new branch `fork/<version>` per release).
2. **Commit `fix(bridge)`:** upstream `main` after 0.8.4 already changed `syncServers()` – it registers static
   services of *remote* nodes, but still skips local static ones (`localStatic`). Resolve the conflict by keeping the
   `ServiceSync.plan(…)` call: `ServiceSync` registers all `proxied` services incl. remote ones (it uses the
   service's `host`), so nothing of upstream gets lost. If upstream registers local static services itself one day,
   drop this commit (run `ServiceSyncTest` against their code first – the velocity.toml cases).
3. **Commit `fix(send)`:** check whether upstream changed `sendPlayer()`, the send routes or the SDK's
   `request`/`handle` mechanism. If upstream gives `send` an answer itself, drop this commit.
4. **Commit `fix(panel): delete buttons …`:** upstream `main` (12 commits after 0.8.4) still has `confirm(…)` in the
   template of `permissions.vue`. If upstream fixes it, keep their version and drop the fork's functions; keep the test.
   Run `test/unit/template-globals.ts` after every merge – it finds the same mistake in new pages.
5. **Commit `feat(perms): change the order of a track`:** upstream `main` changed `panel/cli/craftdeck.mjs` a lot –
   a conflict in the `perms track` case is likely; keep upstream's code and add the `insert` branch again (the op and
   its fields are in `test/unit/cli-tracks.ts`). `Permissions.java` was unchanged on upstream `main` when this was
   written. If upstream adds an op for the order itself, compare the semantics (1-based position, move vs. refuse a
   group that is already in the track) before dropping the fork's op: the panel's buttons send `track.insert`.
   **Commit `fix(perms): report track changes …`:** if upstream checks the `DataMutateResult`s itself, keep theirs and
   drop `TrackOps.append()`/`remove()`; the error messages are asserted in `TrackOpsTest`, not in the panel.
6. Run the tests (below) and build (`./build.sh`, `scripts/release.sh`).
7. **Build id:** always build with an own id, e.g.
   `CRAFTDECK_BUILD_ID="$(node -p "require('./panel/package.json').version")+fork.$(git rev-parse --short HEAD)" scripts/release.sh`.
   A build with the plain version (`0.8.5`) would replace the upstream `versions/0.8.5` folder on install – and with
   it the way back to the release.
8. **Bridges:** the fingerprint is a hash of `sdk/src`, `sdk/version.properties` and `bridge/<platform>/src`. The fork
   only changes `bridge/velocity`, so only the proxy's bridge differs from upstream (Paper bridges stay identical
   to the release). After an install the Updates page shows the proxy bridge as *outdated* until it is swapped
   (`craftdeck update bridge <proxy> now|on-restart`). The panel does not check fingerprints when a service starts.
9. **Updater:** the `release` channel offers every newer GitHub release of `updates.repo` (or the repo in
   `build.json`); *Update & restart* would replace the fork with plain upstream. Keep `autoInstall=false` (default)
   or set the channel to `off` (`craftdeck update channel off`) and install fork builds with `scripts/install.sh`.

## Tests of the fork

| Test | What it covers |
|---|---|
| `java -cp "dist/craftdeck-bridge-velocity-1.0.0.jar:.cache/velocity.jar" test/unit/ServiceSyncTest.java` | which services the proxy bridge registers: static like dynamic, not vanilla/the proxy/stopped ones, never twice when velocity.toml has them (same name, same address under another name, other case), velocity.toml entries never changed or removed, re-registering after a stop or a port change |
| `java -cp "dist/craftdeck-bridge-velocity-1.0.0.jar:.cache/velocity.jar" test/unit/SendRequestTest.java` | the bridge's answer to `player.send` for every Velocity connection status |
| `node --experimental-strip-types --no-warnings test/unit/player-send.ts` | the panel's decision: the proxy that has the player decides, unknown/unreachable targets, old bridges, no proxy, timeouts are never ok |
| `java -cp "dist/craftdeck-bridge-velocity-1.0.0.jar:.cache/maven/api-5.4.jar" test/unit/TrackOpsTest.java` | `track.insert`/`append`/`remove` with a fake LuckPerms track: moving up/down/to the ends, inserting new groups, positions outside the track change nothing, a failed insert restores the order, appending a group that is in the track and removing one that is not are errors, the position of a request (JSON doubles, strings, refused values) |
| `node --experimental-strip-types --no-warnings test/unit/cli-tracks.ts` | what `perms track … create/delete/append/remove/insert` sends, refused positions, the proxy's message and a refusal (exit code) are printed |
| `node --experimental-strip-types --no-warnings test/unit/template-globals.ts` (after `pnpm install` in `panel/`) | no template of the panel calls a browser global (`confirm`, `alert`, `window` …) that Vue resolves on the component – the check itself is tested with small components first |
| `CRAFTDECK_HOME=<test home> TEST_PORT=<proxy port> python3 test/scenario_static_proxy.py` | end to end on a test node: a static Paper task created by craftdeck is registered at the proxy (velocity.toml untouched), a player is sent there, sends to unknown/stopped targets are HTTP 422 and a CLI error, unregistered on stop, registered again on start |
