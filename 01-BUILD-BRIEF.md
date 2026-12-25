# 01 — BUILD BRIEF · NetFVP Super, from scratch (clean-room, everything included)

This is a **from-zero build**. Nothing in here refers to the decompiled APK and no line number needs to be
found: every behaviour is stated as a requirement, every decision lives in the Kotlin kit that ships
with this pack (`KOTLIN-KIT-SOURCES.md` / `KOTLIN-KIT-TESTS.md`, 38 source files + 30 JUnit tests,
no Android imports), and the clickable reference build (`REFERENCE-PROTOTYPE.md`) names the screens,
cards, badges and wording. Build order and the 36 prompts that go with this brief are in
`02-BUILD-PROMPTS-B01-B36.md`.

"Light" = **one app module + one pure-Kotlin `:kit` module**, one preferences group per feature
(no 137-field flat class, no dead switch: every pref has a reader), no Firebase/GMS dependency, no
analytics, no network permission beyond what the VPN itself needs. Everything from rounds 1–8 is
included; nothing is optional.

---

## 1. Identity, SDK, build

| | |
|---|---|
| Application id / package | `com.netfvp.super` (`:app`), kit `com.netfvp.super.engine.*` + `com.netfvp.super.feature.*` in `:kit` |
| Language | Kotlin 2.1+, Jetpack Compose (BOM 2025.x), Material 3 |
| minSdk / targetSdk / compileSdk | 24 / 36 / 36 |
| Build | Gradle KTS, KSP for Room, `kotlinx.serialization` JSON for prefs groups + backup, DataStore Preferences, Room 2.7, WorkManager, JUnit 4 for the kit |
| No | Firebase, GMS, Play Services SDK, analytics/crash SDK, ads SDK, telemetry upload, `android:debuggable`, exported components other than the launcher and the QS tile |
| Permissions | `BIND_VPN_SERVICE` (service), `INTERNET` (only if the feed/update features are kept on — they are opt-in and off by default), `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SPECIAL_USE` (VPN), `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, `QUERY_ALL_PACKAGES` (app list — declare the `<queries>` intent instead where possible), `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (**only** the user-triggered settings intent; the direct request needs an honest rationale and Play review), `USE_BIOMETRIC` (vault), `SCHEDULE_EXACT_ALARM` only if the night guard needs it (WorkManager is enough) |

**Release hygiene is part of the skeleton** (`ManifestAuditPolicy` in the kit encodes the rules):
`debuggable=false`, `allowBackup=false` + explicit `dataExtractionRules`, no exported activity except the
launcher (`android:exported="true"` with MAIN/LAUNCHER only), QS tile service bound with
`android.permission.BIND_QUICK_SETTINGS_TILE`, receivers/tile `exported="false"` unless the system
binds them by permission, `BootReceiver` **not** `directBootAware` (it reads credential-encrypted
prefs), `network_security_config` with `cleartextTrafficPermitted="false"` for own traffic, R8 on,
no `System.out`, no hard-coded keys. A `ManifestAuditPolicy.audit()` call in a unit test asserts the
shipped manifest spec equals `ManifestAuditPolicy.fixed(ManifestAuditPolicy.SHIPPED)`.

---

## 2. Architecture

```
:kit  (pure Kotlin JVM — no android.*, JUnit-tested, compiles in the IDE without the SDK)
  com/netfvp/super/engine/
    packet/PacketParser.kt · packet/NetAddr.kt · dns/DnsCodec.kt
    config/FirewallConfig.kt          (grouped configs, AppPolicy, NetworkSnapshot, Verdict, enums, BlockCodes)
    rules/RuleEngine.kt               (staged, ordered decision pipeline)
    telemetry/EngineTelemetry.kt      (AtomicLong → 1 Hz TelemetrySnapshot)
    vpn/FlowUidCache.kt · vpn/TunnelPlan.kt · vpn/VpnTunnelAdapter.kt (builder adapter lives in :app) · vpn/TunnelIo.kt
  com/netfvp/super/feature/
    apps/       AppActionCatalog · AppOverflow · RelatedUids
    network/    NetworkCatalog · PortCatalog
    isolation/  IsolationWifiPolicy
    permissions/PermissionManagerModel
    policy/     DefaultModePolicy
    log/        FlowLogModel
    domain/     DomainRuleSet
    settings/   EngineOptions
    tunnel/     VpnSwitch
    guard/      AntiKickPolicy · AntiPushPolicy · AntiDisconnectPolicy · AttackSinkholePolicy
                AntiBatteryKillPolicy · SinkholeAutoSeal · ThreatPreventionPolicy
    stream/     StreamSafeMode · LiveHoldPolicy · StreamHoldHarden · AntiFingerprint
                WriteGuardPolicy · HoldResilience
    audit/      ManifestAuditPolicy
    backup/     BackupCoverage
    security/   AppLockPolicy

:app  (Android)
  NetFvpApp.kt  ·  di/AppGraph.kt (manual singletons, no Hilt)
  data/prefs/   PrefStore.kt (DataStore, one JSON object per group) · PrefGroups.kt (the @Serializable configs)
  data/db/      AppDatabase.kt · entities/ · daos/   (8 tables, §4.2)
  data/repo/    RuleRepository · LogRepository · RuleListRepository (domains, endpoints, host lists)
                BackupRepository · ThreatFeedRepository · PrefRepository
  service/      VpnController (single owner of on/off) · NetFvpVpnService · TunnelPlanBuilder
                PacketPipeline (RuleEngine call + counters) · SinkholeLoop · ThreatGuard
                HoldController · BatteryGuard · BootReceiver · WatchdogWorker · NetFvpTileService
                Notifications · AdGuardSupport · AntiFingerprintEngine · WriteGuardExecutor
  ui/           AppRoot (Scaffold + NavigationBar) · home/ · apps/ (list, simple list, AppControlSheet)
                network/ · isolation/ · perms/ · stream/ (Stream Mode + Stream Hold) · log/
                settings/ (engine options, protocols, threat, battery, backup, app lock, vault)
                about/ (limits, code glossary, mode table)
                components/ (Badge, SwitchRow, GapList, CodeLine, LimitBlock, StatTile, StackTable)
```

Rules: the **kit decides, the app renders**. Every switch row, label, default, badge text, limit line and
reason code comes from a kit object; a composable must not contain a decision or a vendor host list.
`:app` never hard-codes a string that exists in the kit or in `res/values/strings.xml`.

---

## 3. The mode model (one table rules the whole app)

`Mode` is a single enum in the app; every subsystem asks it. This is the table every guard implements
(`AttackSinkholePolicy.modeCoverage()`, `SinkholeAutoSeal.modeCoverage()`, `AntiBatteryKillPolicy.ArmedModes`).

| Mode | entered by | what it freezes | sinkhole cut | sinkhole seals | hold profile |
|---|---|---|---|---|---|
| `NORMAL` | default | — | yes | yes, persisted | no |
| `STREAM` | Stream Mode (`StreamModePlanner`) | nothing (Stream Mode is block-only: it never changes the tunnel; see `StreamSafeMode`) | yes | yes, persisted | no |
| `STREAM_HOLD` | Stream Hold (`LiveHoldPolicy`) | 37 cells in 6 groups (§7), pinned endpoints outrank every block | yes, **never against a pinned endpoint** (`SINKHOLE_PINNED_SKIP`) | yes, **RAM-only** while the write guard is on | yes |
| `LOCKDOWN` | the lockdown switch | allow-list only (`lockdownEssentialOnlyDefault`), no DNS/QUIC/DoH bypass | yes | yes, persisted | no |
| `ISOLATION_BOX` | the Isolation Box | per-app Wi-Fi policy + its own profile (`isolation*` prefs) | yes | yes, persisted | no |

There is **no mode in which the sinkhole is disabled**. The only exemption is a pinned Stream Hold
endpoint, plus `SinkholeConfig.allowList` / `SealConfig.allowHosts` (the phone's own DoH resolver,
captive-portal probe) and the IPv4-multicast/private guards.

VPN switch state machine (`VpnSwitch`): `OFF → STARTING → ON → RECONNECTING → ON`, with `REVOKED`,
`LOCKED` (kernel lockdown after revoke) and `DENIED` (a competing always-on VPN holds
`VpnService.prepare()`). **One writer**: `VpnController.setEnabled(Boolean)` persists
`prefs.vpn.enabled` and is the only code that calls `startForegroundService` / `stopSelf`.

Anti-kick (`AntiKickPolicy`): backoff `0, 2, 5, 15, 60` s, `maxAttempts = 5`, counter resets after
`stableAfterMs = 60_000`, readiness `ARMED / DEGRADED / DISARMED` with gaps.

Battery guard (`AntiBatteryKillPolicy`): three targets and their gaps —
`APP` (fgs, watchdog, exitInfo, standbyAware, alert), `MODES` (holdLatch, modeGuard, bootRestart),
`VPN_FW` (oem, always-on VPN, exemption). `AbPolicy.overall()` is the Home badge;
`AbPolicy.plan(BatteryState, ArmedModes)` is the recovery plan; `AbPolicy.restoreOrder()` is the
7-step restore order used by the boot receiver.

---

## 4. Data model

### 4.1 Preferences — one group per feature, JSON in DataStore

`PrefStore` keeps each group under its key (`pref.<group>`) as one serialized JSON object; a missing
group yields the default instance. **Every field of every kit config is a pref** — nothing else.

| group key | mirrors | notable fields (all in the kit class, defaults as shipped) |
|---|---|---|
| `vpn` | `VpnSwitchConfig` + `vpnEnabled` | `enabled=true`, `alwaysOnVpnTakenByOther=false`, `kernelLockdown=false`, `antiKickArmed=true` |
| `antiKick` | `AntiKickConfig` | `antiKickArmed=true, reconnectOnRevoke=true, alertOnRevoke=true, blockOtherVpnApps=false, warnAlwaysOnVpn=true, warnBatteryOptimisation=true, maxAttempts=5, stableAfterMs=60_000` |
| `antiPush` | `PushConfig` | `blockPushGlobal=true, blockPushMqttPorts=true, blockOverlaySignalingGlobal=true, exemptPackages=∅, keepCoreAlive=true` |
| `antiDisconnect` | `AntiDisconnectConfig` | `enabled=true, quarantineCompeting=true, blockOtherVpnPorts=true, blockOtherVpnHosts=true, alert=true, requireKernelLockdown=true` |
| `sinkhole` | `SinkholeConfig` | `enabled=true, scanPortThreshold=8, floodPps=60, blockMinutes=15, rampMaxMinutes=60, maxEntries=64, allowList=∅` |
| `sinkholeSeal` | `SealConfig` | `master=true, autoSeal=true, loop24x7=true, intervalSeconds=30, respectWriteGuard=true, allowHosts=∅` |
| `threat` | `ThreatConfig` | `ddos=mining=phishing=load=virus=malware=true, floodPps=60, connPerUid=96, halfOpenCap=64, miningPorts=MINING_PORTS, c2Ports=C2_PORTS, brandTokens=BRANDS, storeHosts=STORE_HOSTS, trustedInstallers=TRUSTED_INSTALLERS, maxNxdomainPerMinute=6, maxSubdomainsPerMinute=40` |
| `battery` | `AbConfig` | `master=true, fgsRestart=true, watchdogFix=true, exitInfo=true, standbyAware=true, holdLatch=true, modeGuard=true, bootRestart=true, oemGuide=false, killAlert=true` |
| `stream` | `StreamModeProfile` + `StreamGlobalKey` | Stream Mode profile (§7.1) — no tunnel change, block-only |
| `hold` | `HoldProfile` (23 cells) | `paranoid, overlay, popup, push, notif, bgTrackers, fbTrackers, portScan=true` + the two extra block cells of the full 37-cell table (§7.2) |
| `holdHarden` | `HoldHarden` (14) | keepalive, dnsfreeze, handover, priority, noUpdate, cdnFailover, adBlock, adId, zeroLog, noMeta, tls13, dohOnly, noStun, noIcmp, noLeak, ttlNorm (all `true`) |
| `fingerprint` | `FpProfile` | `dns0x20=true, ednsPad=true, uniformAnswer=true, uaCanon=false, ja3Norm=false, proxyEgress=false` (tier-B proxy controls default off) |
| `writeGuard` | `WriteGuard` | `noDb, noDnsPersist, noPcap, ringOnly, noPrefs, noJobs, noWidget, noExport` = all `true` while hold is active |
| `resilience` | `HoldResilience` | `fastPath, tcpTune, wifiLowLatency, quicMedia, noPortalProbe, tls13Peek, trimRing, watchdogDefer` = all `true` |
| `network` | `NetworkCatalog` (groups, masters, protocols) | 3 master surfaces, 13 protocol rows ON=blocked, lockdown/transport/roaming locks |
| `defaults` | `DefaultsPolicy` | per-network-type default allow/block, screen-on/off matrix, `blockByDefault=true` (zero-trust allow-list) |
| `isolation` | `IsolationWifiPolicy` + isolation profile | `mode=ALLOWLIST`, per-app allow set, `isolationStripAdsTrackers, isolationBlockBgAndLan, isolationBlockCleartextQuicStun, isolationAirGapOffline, isolationForceProxy, isolationWipeClipboardOnSwitch` |
| `log` | `FlowLogModel` | retention, `noLogPolicy=false`, hosts import text |
| `appLock` | `AppLockPolicy` | `engineEnabled=false`, `lockout` persisted `AttemptState`, `relockEvents` |
| `vault` | vault crypto | `pinEnabled`, `patternEnabled`, `biometric`, `autoRelockSeconds=30`, salt+hash only (never the secret) |
| `feed` | `ThreatFeedRepository` | `feedsEnabled=false`, `feedUrls=[]`, `requireSignedFeed=true` |
| `ui` | — | theme, dynamic colour, column visibility, simple/advanced list, row layout |

**Backup v4** (`BackupCoverage`): envelope `{"format":"net_fvp_super_backup_v4","schemaVersion":4,"exportedAt":…,"prefs":{…group objects…},"appRules":[…],"lists":{…}}`;
`validateImport()` must return `BACKUP_V4_OK` only when the format string, version, and **every one of
`BackupCoverage.PREF_KEYS` + the round-4…8 added keys** and all 71 rule fields are present;
`BACKUP_V3_INCOMPLETE` migrates a v3 file and reports what it could not carry; `BACKUP_NO_FORMAT`,
`BACKUP_UNKNOWN_FORMAT`, `BACKUP_V4_TRUNCATED`, `BACKUP_V4_INCOMPLETE` refuse with a readable message.
`SECRETS_NEVER_EXPORTED` (PIN/pattern salts+hashes) and `DEVICE_BOUND` (vault master key handle) never
leave the device. `PREF_KEYS` is the canonical key list — if you add a pref you add it there and the
test `BackupCoverageTest` fails until you do.

### 4.2 Room — 8 tables, DB version 1 (fresh install, no legacy migration)

`app_rule` — one row per package; columns are exactly `BackupCoverage.RULE_FIELDS` (59 policy booleans +
`appName, packageName, uid, isSystemApp, hasInternetPermission, hasNearbyPermissions, isCustomConfigured,
isAppLocked, isLivestreamSafe, isPaymentApp, lastUpdatedMs` + counters `blockedHits, bytesRx, bytesTx`).
`app_permission_policy` — package, domain, decision, note. `endpoint_rule` — host/cidr, action, note,
scope. `dns_blocklist` — domain, category, source, createdAt. `domain_rule` — pattern, mode (ALLOW/BLOCK,
`DomainRuleSet` precedence), isHostsEntry. `connection_log` — tsMs, packageName, uid, host, ip, port,
proto, decision, code, reason, bytes — pruned by retention, **never written while `zeroLog` is active**.
`isolation_wifi` — packageName, allowed. `threat_cut` — key (ip/uid/domain), kind, untilMs, rampMinutes,
createdAtMs, reason.

Defaults on first launch: **zero-trust allow-list** — a new app is blocked unless allowed
(`DefaultModePolicy` default `blockByDefault=true`), `quarantineNewInstalledApps=true` behaviour is a
notification + blocked-by-default, `lockdownEssentialOnlyDefault=true`.

---

## 5. The engine (what the VPN service does)

**Build the tunnel** with `TunnelPlanner.plan(config, snapshot, policies)` → `VpnTunnelAdapter.apply(builder, plan)`:
TUN with MTU 1500, IPv4 `10.215.173.1/2`, IPv6 `fd00:10:215:173::1/2`, routes for the selected apps
(or all), DNS servers from the plan, `setBlocking(true)`, `addDisallowedApplication(self)`.
`VpnTunnelAdapter` validates every package before `addAllowedApplication` (skip unknown).

**Read loop** (`TunnelIo`): blocking reads on a dedicated thread → bounded queue → worker threads;
`PacketParser` (IPv4/IPv6 + TCP/UDP, bounds-checked, allocation-light) → `FlowUidCache`
(`ConnectivityManager.getConnectionOwnerUid` behind a TTL/LRU cache) → `RuleEngine.evaluate(ctx)` →
`Verdict(decision, category, reason, sinkholeDns, action)`; counters via `EngineTelemetry`
(AtomicLong → one `TelemetrySnapshot` per second, never more).

**DNS** (`DnsCodec`): parse question, apply `DomainRuleSet` + blocklists + category rules +
`ThreatPreventionPolicy` (phishing score, DGA, DNS tunnel) + hold rules, answer with the configured
sinkhole shape (`0.0.0.0`, `::`, `NXDOMAIN`) from `DnsCodec.SinkholeMode`, else forward. DoH/DoT only
when `dohOnly`/`blockDoh*` say so; plain 53 blocked when `blockPlainDns`; EDNS padding and 0x20
randomisation when the fingerprint group says so; uniform answer TTL when it says so.

**Every-second duties** (all in one scheduler owned by the service, no per-packet coroutines):
1. `EngineTelemetry` snapshot → UI StateFlow.
2. `HoldController.tick()` — hold timer, pinned-set refresh, end-of-live detection.
3. `AntiKickPolicy` attempt timer, reconnect countdown.
4. **`SinkholeLoop`** — every `SealConfig.intervalSeconds` (30 s): `SinkholeAutoSeal.sweep(state, cfg, input, nowMs)`;
   every 3rd sweep adds one discovered host; candidates come from the six sources (`MANUAL, DISCOVERY,
   DNS_LOG, FLOW_LOG, STREAM, PORT_SCAN`); sealed hosts become `dns_blocklist` + `domain_rule` rows (BLOCK)
   or RAM-only rules when `respectWriteGuard` and a hold with the write guard is active.
5. **`ThreatGuard`** — `ThreatPreventionPolicy.evaluate(event)` for DDoS (floodPps), load
   (connPerUid/halfOpenCap), mining, phishing, virus, malware → rule + sinkhole cut + log with the code.
6. `WriteGuardExecutor` — when hold + write guard: skip/defer/RAM-ring all 11 write sources of
   `WriteGuardPolicy.SOURCES`, apply `LOG_DB_PRAGMAS`, report a `WritePlan` every minute.
7. `AntiFingerprintEngine` — apply `FootprintGuard.profile`; `probe()` for the probe card.
8. `HoldResiliencePolicy` — fast path for pinned edges, TCP options, Wi-Fi low-latency lock, QUIC media
   on pinned edges, no captive-portal probes, TLS 1.3 floor by ClientHello peek, ring trim under memory
   pressure, watchdog defer.
9. `BatteryGuard` — heartbeat into `ExitInfo`-based death detection (`ActivityManager.getHistoricalProcessExitReasons`),
   `PowerManager.isIgnoringBatteryOptimizations`, `UsageStatsManager` standby bucket → `BatteryState`.

**Revoke** (`onRevoke`): state `REVOKED`, log, alert, `AntiKickPolicy.decide(KickEvent.REVOKE)` →
re-arm with backoff, `AbPolicy` gap `AB_*`, and **kill-cause tag `BATTERY_KILL`** when the revoke is
attributed to a battery kill (no user stop, no other VPN).

**Boot** (`BootReceiver`, `BOOT_COMPLETED` only, not direct-boot): if `prefs.vpn.enabled` and
`autoStartOnBoot` (`bootRestart` in `AbConfig`) → start the service; then re-arm modes in
`AbPolicy.restoreOrder()` (VPN → hold latch → anti-kick → isolation → firewall → watchdog → alert).
A persisted hold latch (`hold.latched.json`, RAM-independent) restores a held room after a restart.

---

## 6. The screens (8 destinations)

Bottom bar: **Home · Apps · Network · Isolation · Perms · Stream · Log · More** (8 items, labels from the
kit, no icons required — the prototype's order). Every card: title, state badge, rows, a `LIMITS`
block printed verbatim from the kit, and a "why" line with the reason code.

**Home** — 7 cards, top to bottom:
1. **VPN SHIELD** — big switch + state badge (`OFF/STARTING/ON/RECONNECTING/REVOKED/LOCKED/DENIED`), OFF warning, reconnect countdown, bytes/packets counters (`EngineTelemetry`), "Stop" and "Simulate revoke".
2. **Anti-kick** — readiness + gaps, attempt counter & backoff string, 6 switches, "Re-arm from zero", competing-VPN rows (installed/quarantined, "Let it grab the slot" refused while quarantined).
3. **Anti battery kill** — 3 target badges (APP · MODES · VPN_FW) each `ARMED/DEGRADED/DISARMED` + gaps, overall verdict, 9 switches (`fgs, watchdog, exitInfo, standbyAware, holdLatch, modeGuard, bootRestart, oem, alert`), 6-cell kill set, Doze/saver/bucket environment line + its simulator, OEM guide rows with the 3 intents (`ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`, `ACTION_APPLICATION_DETAILS_SETTINGS`), recovery plan, limits.
4. **Sinkhole (auto-seal + total scanner)** — badge `ARMED/PAUSED/OFF`, counters (sealed, scans, discovered, pending), master + autoSeal + 24×7 switches, a live 24×7 line (sweeps, last sweep), 5 mode cells, buttons **Scan all sources**, **Simulate port scan**, **Release cuts**, last report per source (6 numbers), candidate list with source + verdict (`SEAL / SEALED / PINNED / ALLOWED`), sealed rules with mode + RAM tag, doctrine + limits.
5. **Attack prevention** — 6 rows (DDoS, mining, attack page/phishing, load, virus, malware): switch, mechanism/evidence line, ports/hosts, per-row outcome code, `n/6 ARMED`, limits.
6. **Stream Hold** (when a hold exists) — badge `HOLDING / HELD AFTER END / RELEASED`, pinned endpoints, held timer, "Release".
7. **Modes** — the 5-row mode table, active mode highlighted, entry/exit buttons.

**Apps** — simple list (name, UID, allowed Wi-Fi / mobile / screen-off / background chips) and advanced list; search, filter (blocked/all/custom), sort; **AppControlSheet** = `AppOverflow` (quick grid + 9 sections + nav) generated from `AppActionCatalog`: 60 one-click actions, every flag reachable, danger confirm, per-UIA (shared-UID) expansion via `RelatedUids` (toggle applies to the group, conflicts shown). `…` on every row (simple list and isolation too).

**Network** — `NetworkCatalog`: `MASTER` categories (3 surfaces: all-networks master, per-group master, per-row) consistent with each other; transports (12 classes, IWLAN→4G, LTE-CA→5G class per `CellularGenMapper`), SIM, conditions; the `protocols` group (13 rows, ON = blocked, excluded from the all-networks master; `PortCatalog` rows: http80, quic443, plain_dns, dot853, dangerous, smtp, stun_turn, remote_p2p, other_vpn, ftp, tftp, telnet, plain_mail), each row shows LIVE/NEW pref badge; default-mode-per-network matrix (`DefaultModePolicy`) per app.

**Isolation (Isolation Box)** — per-app Wi-Fi pill (`ALLOWLIST` default / `ALL_BLOCKED` / `INHERIT`), the 6 isolation profile switches, `…` per row, fingerprint material v2, "what the box blocks" list with codes (`ISOLATION_*`).

**Perms (Permission Manager)** — route `perm://installed|system|app/<pkg>|preset/<id>`, tabs Installed / System (non-core), filters by `PermissionDomain` (vpn-enforceable marked), readiness banner from those gaps, bulk presets with confirm text and undo, `…` per app, entries show CUT (enforceable by the VPN) vs OS-only.

**Stream** — **Stream Mode** card: profile summary (block-only, no tunnel change), enter/exit, auto-exit guard (`StreamModeGuard` events: clock, wifi change, battery, user stop), requirements checklist (`StreamRequirement` rows with API + why + optional flag), only-blocked counters by `StreamSignal`. **Stream Hold Mode** card: Start / Stop, state badge, room capture (from the pinned flows), pinned endpoints (ip, host, role, PINNED), "End of live" detection (paths/hosts/WS codes), hold countdown, the **37-cell profile in 6 groups** (§7.2) as a grid, per-cell subtitle carrying the warning when a tier-B proxy cell is on, zero-trace and ad banners, limits.

**Log** — `FlowLogModel`: Access tab (ts, app, host/ip:port, decision, code) and DNS tab (ts, app, name, qtype, answer, decision); filters (all/allowed/blocked, app, host), summary (rows/allowed/blocked/apps), row `…` action (add domain rule / allow host / block app — `LogAction` with `needsFiltering`, `createsRule`); hosts-file import (`DomainRuleSet.parseHosts`) appends to `domain_rule`; zero-log banner showing "nothing is persisted" while a hold with `zeroLog` runs; `LogCost` line (ring memory, retention); export only when `noExport` is off and never during a hold.

**More** — Settings: engine options (`EngineOptions` catalog, 55 options in groups), protocols, threat classes, battery, backup (export v4 / import with `validateImport` verdicts), app lock (`AppLockPolicy`: thresholds 5/8/11/14 → 30 s/2 min/10 min/60 min, never reset, PIN gate, sequence rejection, clock-tamper), vault (fail-closed: if the Keystore key is missing, refuse to unlock and offer reset — **never** derive a key from a constant), threat feeds (signed only, opt-in, off by default), theme/UI. **About**: the mode table, the code glossary, the LIMITS list of every kit module, version, no-telemetry statement.

---

## 7. The two profiles, cell by cell

### 7.1 Stream Mode profile (`StreamModeProfile`, block-only)
Stream Mode never touches the tunnel. It turns on the block signal groups (`StreamSignal` roles:
overlay/popup config, PIN challenge, session cut, telemetry; vendor host lists remain the fast path,
`StreamClassifier` is the fallback), records counters per signal, and auto-exits on
`StreamModeGuard` reasons. Enter/exit is one transaction; no reconfiguration of the tunnel at all.

### 7.2 Stream Hold profile — 38 cells, 6 groups (`HoldProfile` + `HoldHarden` + `FpProfile` + `HoldResilience`)

| group | cells | default |
|---|---|---|
| **frozen** (8) | paranoid base (`PARANOID_ZERO_TRUST`: zero-trust default block, FG+BG trackers, DDOS 60 PPS, full PCAP), overlay, popup, push, notif, bgTrackers, fbTrackers, portScan | on |
| **hold** (6) | keepalive, dnsfreeze, handover, priority, noUpdate, cdnFailover | on |
| **block** (2) | adBlock, adId | on |
| **zero** (8) | zeroLog, noMeta, tls13, dohOnly, noStun, noIcmp, noLeak, ttlNorm | on |
| **fp** (6) anti-footprint | dns0x20, ednsPad, uniformAnswer (tier A) · uaCanon, ja3Norm, proxyEgress (tier B) | A on, **B off** |
| **perf** (8) resilience | fastPath, tcpTune, wifiLowLatency, quicMedia, noPortalProbe, tls13Peek, trimRing, watchdogDefer | on |

Count = 8 + 6 + 2 + 8 + 6 + 8 = **38 cells**, taken from the Kotlin objects (`HoldProfile` 8 fields,
`HoldHarden` 16, `FpProfile` 6, `HoldResilience` 8). The reference prototype shows 37 because its hold
group is missing `cdnFailover`; when the two disagree, **the Kotlin object wins** — build 38.

Hold facts: capture the room from flows already open (`FlowRef`); pin endpoints (`RoomEndpoint`);
`LiveHoldPolicy.evaluate` returns `HOLD_PINNED_ALLOW` for pinned traffic and `LIVE_HOLD_END_BLOCKED`
for the control-plane end signal (`END_PATHS`, `END_HOST_PREFIXES end./finish./close.`, `END_WS_CODES
1000/1001/4000/4001`); the pinned set outranks the zero-trust base; a hold is **RAM-only** for rules and
logs (zeroLog), seals stay in RAM; a **force-stop ends the hold** — that is a limit, printed.

Anti-footprint probe card: 9 surfaces, each raw vs held, tier badge A/B/C, FNV-1a id before → after,
`normalized / proxyPending / impossible` counts, banner "hold is not running, so nothing is applied yet".

Write-prevention card: master + 8 switches, 4 counters, "simulate 1 held minute" → `WritePlan` over
11 sources (118 ops, 529 kB not committed, 6 kB RAM ring, 0 kB written, 100 % avoided).

---

## 8. Attack prevention — 6 classes (`ThreatPreventionPolicy`)

| class | detects | default | code |
|---|---|---|---|
| DDoS | single source > `floodPps` (60) pps, half-open > 64, quarantine window | on | `TH_RATE_LIMIT` |
| Mining | 9 ports (`MINING_PORTS`), 10 pool hosts (`MINING_HOSTS`), even on 443 by host | on | `TH_MINING_BLOCKED` |
| Attack page (phishing / fake page) | `phishScore ≥ 2`: punycode +2, brand token +2, one-edit +2, lure +1; a brand's own domain = 0 → DNS `0.0.0.0` before fetch | on | `TH_PHISH_BLOCKED` |
| Load | per-UID connection cap `connPerUid` (96) / burst, scan-flood | on | `TH_LOAD_CAP` |
| Virus | executable extension (`EXEC_EXTENSIONS`) from any host not in `STORE_HOSTS`; install from a non-`TRUSTED_INSTALLERS` package flagged | on | `TH_EXEC_BLOCKED`, `TH_INSTALLER_FLAG` |
| Malware | C2 port list (17), C2 hosts, DGA ≥ 6 NXDOMAIN/min, DNS tunnel ≥ 40 subdomains/min | on | `TH_C2_BLOCKED` |

Off class → `TH_OFF` (log only); below threshold → `TH_PASS`. Each blocked event: rule + sinkhole cut +
log row + one-tap "block this app's ports".

---

## 9. Acceptance — the build is done when

1. `:kit` tests: **all 30 test classes green** (`./gradlew :kit:test`); they are shipped unmodified.
2. Fresh install → VPN starts, `NORMAL` mode, zero-trust default blocks an unknown app (`NEW_APP_DEFAULT_BLOCK`).
3. The 5-row mode table holds: sinkhole cuts in **all five** modes, a pinned endpoint is never cut, hold seals are RAM-only, hold stop clears them.
4. Auto-seal runs after every action and on the 30 s loop; every 3rd sweep discovers a host; turning `autoSeal` off → `PAUSED` and the pending list grows.
5. Six threat classes: each class's sample event produces its code (the kit tests list the samples); off → `TH_OFF`.
6. Battery: defaults → APP ARMED, MODES ARMED, VPN_FW DEGRADED (`AB_NO_ALWAYS_ON`) → overall DEGRADED; always-on VPN on → ARMED; master off → DISARMED; force-stop → `KILLED` + `AB_FORCE_STOP` (hold lost, isolation/lockdown dropped), process kill → re-arm with `BATTERY_KILL` and the hold latch restores; 6 kills exhaust anti-kick → `REVOKED` / retries exhausted.
7. Manifest test: `ManifestAuditPolicy.audit(SHIPPED).isEmpty()` after `fixed()`; release APK `debuggable=false`, no exported non-launcher components, backup v4 round-trips 137/137 + 71/71 + new keys, v3 import reports `BACKUP_V3_INCOMPLETE`.
8. Every card shows its `LIMITS` text; the About screen lists the whole glossary; no pref exists without a reader (a unit test enumerates `PrefGroups` fields and fails on an unused one).
9. No horizontal overflow on a 360 dp phone, 8 bottom destinations fit, dark/light and dynamic colour fine.

---

## 10. Non-goals / do-not

* No cloud account, no analytics, no crash upload, no ads SDK, no Google Play Services dependency.
* No force-stop recovery claim, no "kills malware on the device" claim, no "hides your IP from the
  operator" claim: the VPN limits are printed verbatim (upstream blocking is the router's/ISP's job; a
  VPN sees hostnames, not page content; the kernel stack is always visible rootless).
* No unsigned feed, no redirect-following download, no `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` without
  the rationale text, no `directBootAware` receiver that reads credential-encrypted prefs.
* No hard-coded keys or fallback key derivation; no `debuggable`; no `addJavascriptInterface`; WebView
  hardened and only for the feed/about page if a WebView is used at all.
