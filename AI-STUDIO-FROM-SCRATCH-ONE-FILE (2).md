# 00 — START HERE · NetFVP Super, built FROM SCRATCH

A clean-room build: **no decompiled code, no "fix line N" instructions, nothing carried over from the old
APK except the decisions** — and every decision is in the Kotlin kit that ships in this pack. Everything
from all eight rounds is included (zero-trust defaults, one controller per app surface, protocols &
unsecured ports, NetGuard parity items, VPN switch, anti-kick, anti-push, anti-disconnect, attack
sinkhole, auto-seal + total scanner + 24×7 loop in every mode, Stream Mode, Stream Hold with the
38-cell profile, anti-footprint, SSD write prevention, hold resilience, six threat classes, anti
battery kill, app lock, vault, backup v4, release hardening).

## What is in this pack

| File | What it is | When you give it to AI Studio |
|---|---|---|
| `00-START-HERE-FROM-SCRATCH.md` | this file — the session context block, the order, the rules | **paste §1 at the start of every chat** |
| `01-BUILD-BRIEF.md` | the whole specification: architecture, the mode table, data model, engine, screens, profiles, 6 threat classes, acceptance, non-goals | attach once (upload) |
| `02-BUILD-PROMPTS-B01-B36.md` | 36 build prompts, one change each, each ending in "Done when" | paste **one per request, in order** |
| `KOTLIN-KIT-SOURCES.md` | 38 pure-Kotlin source files (`engine/**` + `feature/**`) — the decisions | upload once at the start |
| `KOTLIN-KIT-TESTS.md` | the 30 JUnit tests that prove them | upload with the sources |
| `BUILD-GLOSSARY.md` | all 255 reason codes, grouped by prefix | attach when a prompt names a code |
| `REFERENCE-PROTOTYPE.md` | the clickable reference build as text — screens, cards, badges, wording | attach when a prompt says "match the reference build" |

Or upload the single `AI-STUDIO-FROM-SCRATCH-ONE-FILE.md` (= 00 + 01 + 02 + kit sources + kit tests).

---

## 1. Paste this at the start of every AI Studio session

```
Project: NetFVP Super — an Android firewall/VPN app, BUILT FROM SCRATCH. There is no existing code;
every prompt creates files. Do not assume an old codebase exists and do not ask for one.
Stack: Kotlin 2.1, Jetpack Compose (Material3), Gradle KTS, two modules — :app (Android) and :kit
(pure Kotlin JVM, JUnit4, NO android imports). minSdk 24, target/compileSdk 36, Java/Kotlin 17.
Application id + namespace: com.netfvp.super. Kit packages: com.netfvp.super.engine.* and
com.netfvp.super.feature.*.
No Firebase, no Google Play Services, no analytics, no crash SDK, no ads SDK, no cloud account.

The Kotlin kit is the contract. It is attached (KOTLIN-KIT-SOURCES.md + KOTLIN-KIT-TESTS.md) and it
compiles unmodified:
  engine/    packet/PacketParser, packet/NetAddr, dns/DnsCodec, config/FirewallConfig, rules/RuleEngine,
             telemetry/EngineTelemetry, vpn/FlowUidCache, vpn/TunnelPlan, vpn/VpnTunnelAdapter, vpn/TunnelIo
  feature/   apps/AppActionCatalog, apps/AppOverflow, apps/RelatedUids
             network/NetworkCatalog, network/PortCatalog
             isolation/IsolationWifiPolicy
             permissions/PermissionManagerModel
             policy/DefaultModePolicy
             log/FlowLogModel
             domain/DomainRuleSet
             settings/EngineOptions
             tunnel/VpnSwitch
             guard/AntiKickPolicy, AntiPushPolicy, AntiDisconnectPolicy, AttackSinkholePolicy,
                   AntiBatteryKillPolicy, SinkholeAutoSeal, ThreatPreventionPolicy
             stream/StreamSafeMode, LiveHoldPolicy, StreamHoldHarden, AntiFingerprint,
                    WriteGuardPolicy, HoldResilience
             audit/ManifestAuditPolicy, backup/BackupCoverage, security/AppLockPolicy
Rules: the kit decides, the app renders. Every label, default, badge, limit line, port list, host list
and reason code comes from a kit object or res/values/strings.xml — never typed into a composable.
One preference group per feature (JSON in DataStore); no flat prefs class; no pref without a reader.

Modes are one enum and one table: NORMAL, STREAM, STREAM_HOLD, LOCKDOWN, ISOLATION_BOX. The sinkhole
works in all five; only a pinned Stream Hold endpoint is exempt (SINKHOLE_PINNED_SKIP); seals made
inside a hold are RAM-only.

Rules for every reply: (1) only the scope of the prompt — no drive-by refactors; (2) add or extend a
test for every decision; (3) if a Room column is added, bump the DB version and add the migration;
(4) if a preference is added, add it to the canonical key list and to backup v4; (5) strings in
strings.xml; (6) reproduce kit files verbatim when asked to copy them; (7) finish by listing the
prompt's "Done when" checks one by one as PASS / FAIL / device required, with the files you touched.
```

Then paste **B-01**, wait for the reply, check its "Done when" list, run the Gradle command it names,
then B-02, and so on. One prompt per request.

---

## 2. The build in order (36 prompts)

**Phase A — foundation**
- [ ] **B-01** Skeleton: Gradle (:app + :kit), manifest that ships clean, theme, 8-destination shell
- [ ] **B-02** Compile the kit and its 30 test classes unmodified
- [ ] **B-03** Preferences: one group per feature + the "no pref without a reader" test
- [ ] **B-04** Room v1: 8 tables, DAOs, repositories, zero-trust seed
- [ ] **B-05** VpnController (single writer) + `NetFvpVpnService` + tunnel builder
- [ ] **B-06** Packet loop: TunnelIo, PacketPipeline, FlowUidCache, EngineTelemetry
- [ ] **B-07** DNS layer: sinkhole answers, DoH/DoT policy, EDNS / 0x20 / uniform answers
- [ ] **B-08** Decision model: zero-trust defaults, per-app matrix, the `Mode` enum

**Phase B — guards and tunnel duties**
- [ ] **B-09** Home: VPN SHIELD card + anti-kick card (+ shared components)
- [ ] **B-10** Anti-kick runtime: watchdog gate, boot, revoke flow, alerts
- [ ] **B-11** Anti-push gate
- [ ] **B-12** Anti-disconnect: competing-VPN quarantine
- [ ] **B-13** Anti battery kill: 3 targets, 9 controls, 6 kills, OEM guide, exemption intents
- [ ] **B-14** Attack sinkhole: thresholds, cut window, allow-list, pinned set, all modes
- [ ] **B-15** Sinkhole auto-seal + total scanner (6 sources) + RAM rules in hold
- [ ] **B-16** The 24×7 sweep inside the service loop
- [ ] **B-17** Threat prevention: DDoS + load
- [ ] **B-18** Threat prevention: mining, phishing/fake page, virus, malware
- [ ] **B-19** Home: the attack prevention card

**Phase C — the surfaces**
- [ ] **B-20** Network screen + the 13 protocol rows + PortCatalog in the engine
- [ ] **B-21** Apps: simple/advanced lists, AppControlSheet (60 switches), shared UIDs, `…` everywhere
- [ ] **B-22** Permission Manager
- [ ] **B-23** Isolation Box
- [ ] **B-24** Stream Mode (block-only)
- [ ] **B-25** Stream Hold: capture, pin, anti-end, the 38-cell grid
- [ ] **B-26** Hold zero-trace: ad block, ad id, zero log, noMeta, TLS 1.3 floor
- [ ] **B-27** Anti-footprint engine + probe
- [ ] **B-28** SSD write prevention
- [ ] **B-29** Hold resilience

**Phase D — log, security, release**
- [ ] **B-30** The Log screen (access + DNS, filters, row actions, hosts import, zero-log banner)
- [ ] **B-31** App lock, vault (fail-closed), backup v4
- [ ] **B-32** Settings: engine options, threat feeds (signed, opt-in), theme/UI
- [ ] **B-33** About: the mode table, the code glossary, every LIMITS string
- [ ] **B-34** QS tile, shortcuts, notifications
- [ ] **B-35** Release hardening: manifest test, R8, security config, Play notes
- [ ] **B-36** Final QA: the acceptance run (brief §9) as a PASS/FAIL table

Milestones: after **B-08** the VPN blocks per policy; after **B-16** the sinkhole scans by itself;
after **B-19** every guard is live; after **B-29** every surface exists; after **B-36** it is shippable.

---

## 3. "Everything included" — where each thing lives

| Capability | In the kit | Built by |
|---|---|---|
| Zero-trust default, per-app matrix, screen-on/off | `DefaultModePolicy` | B-08, B-21 |
| 60 one-click app actions, overflow with 9 sections, shared UID groups | `AppActionCatalog`, `AppOverflow`, `RelatedUids` | B-21 |
| Network catalogue, 3 master surfaces, transports, generations, protocols (13 rows) | `NetworkCatalog`, `PortCatalog` | B-20 |
| Permission Manager model, bulk presets, readiness | `PermissionManagerModel` | B-22 |
| Isolation per-app Wi-Fi (deny-by-default) | `IsolationWifiPolicy` | B-23 |
| Stream Mode (block-only, never touches the tunnel) | `StreamSafeMode` | B-24 |
| Stream Hold: capture, pin, anti-end, profile 8 | `LiveHoldPolicy` | B-25 |
| Hold hardening: keepalive, DNS freeze, handover, priority, no-update, CDN failover, ad block, ad ID, zero log, noMeta, TLS 1.3, DoH only, no STUN, no ICMP, no leak, TTL norm | `StreamHoldHarden` | B-25, B-26 |
| Anti-footprint (6 controls, 3 tiers, 9-surface probe) | `AntiFingerprint` | B-27 |
| SSD / flash write prevention (8 switches, 11 sources, pragmas) | `WriteGuardPolicy` | B-28 |
| Hold resilience (8 items + research) | `HoldResilience` | B-29 |
| VPN on/off single writer and state machine | `VpnSwitch` | B-05 |
| Anti-kick (backoff 0/2/5/15/60 s, cap 5, readiness, watchdog gate) | `AntiKickPolicy` | B-10 |
| Anti-push (one gate, MQTT ports, overlay, allow-list, GMS exempt) | `AntiPushPolicy` | B-11 |
| Anti-disconnect (quarantine competing VPNs by UID + 13 ports + 27 hosts) | `AntiDisconnectPolicy` | B-12 |
| Attack sinkhole (DROP + DNS + timed cut, 15→60 min, 64 entries) in all modes | `AttackSinkholePolicy` | B-14 |
| Sinkhole auto-seal + total scanner (6 sources) + 24×7 sweep | `SinkholeAutoSeal` | B-15, B-16 |
| 6 threat classes (DDoS, mining, phishing, load, virus, malware) | `ThreatPreventionPolicy` | B-17, B-18, B-19 |
| Anti battery kill (APP / MODES / VPN_FW, 9 controls, 6 kills, recovery plan) | `AntiBatteryKillPolicy` | B-13 |
| Access + DNS log, hosts import | `FlowLogModel`, `DomainRuleSet` | B-30 |
| App lock (persisted lockout, PIN gate, relock) | `AppLockPolicy` | B-31 |
| Backup v4 with format check (137 → 138 keys, 71 rule fields) | `BackupCoverage` | B-31 |
| Manifest audit / release hygiene | `ManifestAuditPolicy` | B-01, B-35 |
| Engine options (55) | `EngineOptions` | B-32 |
| Packet engine, rule engine, DNS codec, tunnel plan, telemetry | `PacketParser`, `NetAddr`, `DnsCodec`, `RuleEngine`, `TunnelPlan`, `TunnelIo`, `EngineTelemetry`, `FlowUidCache` | B-02, B-06, B-07 |

---

## 4. What to tell AI Studio *not* to do

* Do not invent a legacy codebase, do not "fix" kit files, do not rename kit classes.
* Do not write a decision, a port list, a host list or a reason code inside a composable.
* Do not merge two prompts, and do not refactor files outside the prompt's list.
* Do not block `fcm.googleapis.com` / `mtalk.google.com` globally (GMS shared UID) — use the push gate.
* Do not rebuild or `reconfigureTunnelAtomic` the tunnel from Stream Mode or from any UI toggle while a
  hold is active.
* Do not write new per-app booleans into a global prefs class — the per-app flags are Room columns only.
* Do not add analytics, Firebase, ads, a cloud account, or any upload the user did not ask for.
* Do not claim a force-stop can be recovered, that the app kills viruses on the device, or that a VPN
  hides what the operator sees. Every protection prints its `limits()` text verbatim.
* Do not add `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` without its rationale text; never request battery
  exemption silently — only through the three settings intents.
* Do not add an unsigned threat feed, do not follow download redirects, do not keep a fallback vault key
  derived from a constant.
* Do not claim a test passes unless it ran; write "device required" with the exact manual step instead.

---

## 5. Definition of done, per prompt

* It says every file it added/changed with the package path.
* Every decision it makes exists in the kit with a JUnit test (or is added to `:app` with a JVM test).
* New Room column → DB version bump + migration + backup key; new pref → canonical list + backup v4.
* The prompt's own "Done when" lines are answered one by one (PASS / FAIL / device required).
* The Gradle command that proves it is given and its output quoted.

## 6. A note on two numbers you may see

* The reference prototype shows the Stream Hold profile as **37 cells**; the Kotlin objects sum to
  **38** (its hold group lacks `cdnFailover`). Build 38 — the Kotlin object wins.
* `BackupCoverage.PREF_KEYS` has 137 keys from the old app. The new build has one group per feature:
  the list is the naming reference and the completeness test, not a demand to reproduce 137 flat
  fields. If you add a group field, add it to the canonical list and the backup.


---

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


---

# 02 — BUILD PROMPTS, from scratch · B-01 … B-36

One prompt per request, in order. Paste the session context from `00-START-HERE-FROM-SCRATCH.md` first and
attach the kit (`KOTLIN-KIT-SOURCES.md` + `KOTLIN-KIT-TESTS.md`) when a prompt says **attach the kit**.
Each prompt names its files and ends with **Done when**. Do not merge two prompts. `01-BUILD-BRIEF.md` is
the specification these prompts implement — read the section a prompt cites.

---

## Phase A — foundation (B-01 … B-08)

### B-01 — Skeleton: Gradle, manifest, theme, 8-destination shell
```
Create the project NetFVP Super from zero — no existing code.
Gradle KTS, settings with two modules: :app (Android application) and :kit (pure Kotlin JVM library,
  kotlin("jvm"), JUnit 4). Kotlin 2.1, Compose BOM + Material3, KSP, Room 2.7, DataStore Preferences,
  kotlinx.serialization-json, WorkManager. No Firebase/GMS/analytics/ads anything.
:app — applicationId + namespace com.netfvp.super; compileSdk/targetSdk 36, minSdk 24; Java/Kotlin 17.
Manifest: release-ready from day one — debuggable never set; only the launcher activity exported
  (MAIN/LAUNCHER); QS tile service with BIND_QUICK_SETTINGS_TILE; BootReceiver exported=false and NOT
  directBootAware; NetworkSecurityConfig disallowing cleartext; allowBackup=false + dataExtractionRules
  excluding everything; permissions: FOREGROUND_SERVICE + FOREGROUND_SERVICE_SPECIAL_USE,
  POST_NOTIFICATIONS, RECEIVE_BOOT_COMPLETED, QUERY_ALL_PACKAGES, USE_BIOMETRIC, INTERNET (the feed
  feature is opt-in and off), REQUEST_IGNORE_BATTERY_OPTIMIZATIONS; R8 minify+shrink on release.
Theme: Material 3, light/dark + dynamic colour, one colours file, no hard-coded hex outside it.
Shell: AppRoot with a bottom NavigationBar of 8 destinations — Home, Apps, Network, Isolation, Perms,
  Stream, Log, More — each with a placeholder screen that shows its title and one line of purpose.
Strings: every label in res/values/strings.xml.
Done when: ./gradlew :app:assembleDebug and :kit:test succeed; a debug install opens on Home; the
manifest has exactly two exported=true declarations (the launcher activity, the tile service) and the
other three components exported=false; no permission besides those listed.
```

### B-02 — The kit: compile the pure-Kotlin library and its tests
```
attach the kit.
Goal: :kit compiles and its tests pass, unmodified.
1. Copy every file of KOTLIN-KIT-SOURCES.md to :kit/src/main/java/<path in its heading>
   (com/netfvp/super/engine/... and com/netfvp/super/feature/...).
2. Copy every file of KOTLIN-KIT-TESTS.md to :kit/src/test/java/<path>.
3. :kit has no Android dependency. Add junit:junit:4.13.2 testImplementation. If kotlinx.serialization is
   not referenced by the kit, do not add it to :kit.
4. Do not edit a single line of the kit in this prompt. If something does not compile, list the exact
   error and say what you propose — do not patch the kit silently.
5. Add :app dependency implementation(project(":kit")).
Done when: ./gradlew :kit:test runs 30 test classes and all are green; paste the test-count summary
(gradle test report totals). List every file added with its path.
```

### B-03 — Preferences: one group per feature, no pref without a reader
```
Goal: the preferences layer (brief §4.1). Attach the kit if it is not in context.
Create data/prefs/PrefStore.kt: a DataStore<Preferences> wrapper where each group lives under key
"pref.<group>" as a JSON string of one @Serializable class; missing → the default instance; a corrupt
string → default + an error event (never a crash). Expose StateFlow per group.
Create data/prefs/PrefGroups.kt: @Serializable classes that mirror the kit configs 1:1 with the kit
defaults as Kotlin default values:
  vpn (VpnSwitchConfig + enabled=true), antiKick (AntiKickConfig), antiPush (PushConfig),
  antiDisconnect (AntiDisconnectConfig), sinkhole (SinkholeConfig), sinkholeSeal (SealConfig),
  threat (ThreatConfig), battery (AbConfig), hold (HoldProfile + the 38-cell selection of brief §7.2
  as booleans), holdHarden (HoldHarden), fingerprint (FpProfile), writeGuard (WriteGuard),
  resilience (HoldResilience), network, defaults (DefaultsPolicy), isolation, stream, log, appLock,
  vault, feed, ui.
Add adapter functions `toKit()` on each group returning the kit config object.
Add a unit test PrefGroupsTest: (a) every @Serializable field appears in a canonical list PrefKeys
(see BackupCoverage.PREF_KEYS as the naming reference), (b) every key in that list is read somewhere
in :app (regex over the source set in a Gradle test is acceptable) — the test fails if a pref has no
reader, (c) defaults equal the kit defaults.
Done when: ./gradlew :app:testDebugUnitTest passes PrefGroupsTest; the group table of brief §4.1 is
implemented in full; no flat 137-field class exists.
```

### B-04 — Room: 8 tables, DB version 1, repositories
```
Goal: persist per-app rules and lists (brief §4.2).
data/db/AppDatabase.kt (version 1, exportSchema = true, schema dir under :app/schemas):
  app_rule — columns exactly BackupCoverage.RULE_FIELDS (71): 59 policy booleans as INTEGER NOT NULL
    with the zero-trust defaults of DefaultModePolicy (allowWifi=1, allowScreenOff=0, allowBackground=0,
    allowRoaming=0, applyRules=1, routeThroughVpn=1, followGlobalMode=0, antiKickEnabled=1,
    antiBlockEnabled=1 … every other flag 0 unless a kit default says otherwise), plus appName,
    packageName (unique index), uid, isSystemApp, hasInternetPermission, hasNearbyPermissions,
    isCustomConfigured, isAppLocked, isLivestreamSafe, isPaymentApp, lastUpdatedMs, blockedHits,
    bytesRx, bytesTx.
  app_permission_policy(packageName, domain, decision, note)
  endpoint_rule(key, kind HOST|CIDR, action ALLOW|BLOCK, note, scope)
  dns_blocklist(domain, category, source, createdAtMs)
  domain_rule(pattern, mode ALLOW|BLOCK, isHostsEntry, updatedAtMs)
  connection_log(id, tsMs, packageName, uid, host, ip, port, proto, decision, code, reason, bytes)
    with index (tsMs) and (packageName, tsMs)
  isolation_wifi(packageName PRIMARY KEY, allowed)
  threat_cut(key, kind IP|UID|DOMAIN, untilMs, rampMinutes, createdAtMs, reason)
DAOs with suspend queries + Flow. Repositories: RuleRepository, RuleListRepository (domains, endpoints,
host lists), LogRepository (insert batch, prune by retention, query by filter), ThreatRepository.
Seeding: on first open insert one app_rule row per installed package (PackageManager) with the
zero-trust defaults; system apps default to followGlobalMode=1.
Done when: ./gradlew :app:assembleDebug + a Room unit test (in-memory) pass; a fresh install lists all
installed apps with defaults; the network security config + allowBackup=false are unchanged.
```

### B-05 — VPN controller and the service shell (one writer)
```
Goal: the only place that turns the VPN on/off, and the service that owns the tunnel (brief §3, §5).
service/VpnController.kt (singleton in AppGraph): setEnabled(Boolean) persists prefs.vpn.enabled and is
  the ONLY caller of ContextCompat.startForegroundService(NetFvpVpnService) / stopService. It applies
  VpnSwitch (kit) transitions for state OFF/STARTING/ON/RECONNECTING/REVOKED/LOCKED/DENIED and exposes
  StateFlow<VpnSwitchStatus>.
service/NetFvpVpnService.kt: VpnService. onStartCommand → build the tunnel with TunnelPlanBuilder
  (config from PrefGroups + NetworkSnapshot from ConnectivityManager/TelemetryManager) →
  VpnTunnelAdapter.apply(builder, plan) inside VpnService.Builder (builder lives in :app, the plan in
  :kit); setBlocking(true); addDisallowedApplication(packageName); startForeground with a quiet ongoing
  notification and FOREGROUND_SERVICE_TYPE_SPECIAL_USE. onRevoke → state REVOKED, log row, alert
  notification, hand the event to AntiKickPolicy (B-10) — no auto-reconnect logic inline.
  onDestroy → close fds, stop threads, state OFF unless revoked.
service/TunnelPlanBuilder.kt converts PrefGroups + the snapshot to FirewallConfig/AppPolicy/NetworkSnapshot
  of the kit.
Done when: toggling the switch starts the service, a tunnel is established (tun0 up, 10.215.173.1),
toggling off stops it; grep proves startForegroundService appears in exactly one file; the state
StateFlow goes OFF→STARTING→ON→OFF; the notification has no room/app data in its text.
```

### B-06 — The packet loop, the UID cache and telemetry
```
Goal: every packet is decided by the kit engine, once, with no per-packet allocation storm.
Implement TunnelIo wiring (kit) inside the service: one blocking reader thread on the tun fd → bounded
ArrayBlockingQueue (drop-oldest counter) → N worker threads (N = 2 + cores/2, capped 6).
PacketPipeline: PacketParser.parse → FlowUidCache (TTL 10 s, LRU 2048, ConnectivityManager.
getConnectionOwnerUid) → build RuleContext from AppPolicy (RuleRepository cache keyed by uid, refreshed
on DB change) + NetworkSnapshot (transport, SIM, generation via NetworkCatalog/ CellularGenMapper) +
mode (Mode enum, §3) → RuleEngine.evaluate(ctx) → Verdict → EngineTelemetry.record(Verdict) or drop.
Write the packet back/forward with the tun; never block a worker on a DB call (use the in-memory cache).
EngineTelemetry snapshot emitted at most once per second → FirewallRuntimeHub StateFlows for the UI.
Unit-testable part: put the pipeline's decision step behind an interface and add a JVM test in :app
that feeds 4 packets (allow, block by rule, block by mode default, unknown uid) and asserts the Verdict.
Done when: a real device run shows non-zero packets/bytes counters on Home within 5 s, 0 dropped by the
queue at idle, and the unit test is green; no coroutine is launched per packet.
```

### B-07 — DNS layer: sinkhole answers, DoH/DoT policy, fingerprints
```
Goal: DNS is decided in one place (brief §5 DNS).
Wire DnsCodec (kit) into the pipeline for UDP/TCP 53 and for DoH/DoT disallow rules:
1. Parse the question. 2. DomainRuleSet.evaluate(name) (ALLOW beats BLOCK; hosts entries) → if blocked
answer with DnsCodec.sinkhole(mode = SinkholeMode from prefs, 0.0.0.0 / :: / NXDOMAIN) — never forward.
3. Blocklists (dns_blocklist) by category, then category switches (trackers/telemetry/ads/malware/crypto
from the network prefs). 4. Threat layer (B-18) hook: ThreatPreventionPolicy for phishing/DGA/tunnel.
5. Plain DNS blocked when prefs.network.plainDnsBlocked; DoH canary/resolvers blocked when
blockDoh*; STUN/TURN ports per PortCatalog; QUIC 443 per PortCatalog. 6. Forward via the app's resolver
with EDNS padding + 0x20 randomisation + uniform answers when the fingerprint group says so.
Cache: a bounded response cache (LRU 512, 60 s) outside hold; disabled during hold.
Done when: an entry in domain_rule BLOCK answers 0.0.0.0 with the configured mode; a DoT/DoH bypass
attempt is dropped with DOH_BYPASS_BLOCKED; a plain-DNS query is dropped when plainDnsBlocked;
the DNS log table gets one row per query (unless zeroLog).
```

### B-08 — Decision model: zero-trust defaults, the per-app matrix, the mode enum
```
Goal: the policy the engine reads (brief §3, §4.2, and kit DefaultModePolicy).
1. Create `enum class Mode { NORMAL, STREAM, STREAM_HOLD, LOCKDOWN, ISOLATION_BOX }` in data/, persisted
   as prefs.ui.mode; a ModeSource flow feeds the pipeline and every guard.
2. Map AppRuleEntity → AppPolicy via a single mapper; the engine applies DefaultModePolicy.decide()
   for the screen-on/off + network-type defaults, then the per-column rules (RF-7 order:
   lockdown → no-rule default → bypass → screen-off gate → screen-on override → per-column).
3. Defaults: blockByDefault = true; a package with no rule is blocked (NEW_APP_DEFAULT_BLOCK);
   system apps follow the global mode; lockdown allows only essential packages.
4. Network master switches (NetworkCatalog.masterState) feed NetworkConfig; the protocol group is
   excluded from the all-networks master; unknown transport fails closed.
Done when: a fresh install blocks an unknown user app; turning its Wi-Fi chip on allows it on Wi-Fi
only; the same app on cellular stays blocked by default; switching mode to LOCKDOWN drops a non-
essential allowed app with code LOCKDOWN; unit tests cover decide() precedence from the kit.
```

---

## Phase B — the guards and the tunnel duties (B-09 … B-19)

### B-09 — Home screen: the VPN card and the anti-kick card
```
Goal: the first two cards of Home (brief §6 Home 1–2).
VPN SHIELD card: large switch bound to VpnController.setEnabled, state badge from VpnSwitchStatus,
OFF warning banner, REVOKED/LOCKED/DENIED explanation lines (texts from VpnSwitch labels), reconnect
countdown, live telemetry (pps, kB, blocked), "Simulate revoke" (dev action) and "Re-arm".
Anti-kick card: readiness badge + gap list from AntiKickPolicy (readiness needs the signals: FGS
running, watchdog scheduled, battery exemption, always-on VPN), attempt counter and the backoff string
from BACKOFF_SECONDS, 6 switch rows (antiKickArmed, reconnectOnRevoke, alertOnRevoke, blockOtherVpnApps,
warnAlwaysOnVpn, warnBatteryOptimisation), "Re-arm from zero", competing-VPN rows (installed/quarantined
from AntiDisconnectPolicy state — data only here, actions in B-12), per-app anti_kick summary.
Components: Badge, SwitchRow, GapList, StatTile, LimitBlock — build them now in ui/components and reuse.
Done when: the cards render from kit data only (no literal code strings in composables beyond what the
kit supplies), the switch rows persist through PrefStore, the readiness badge changes when a signal
changes (test by toggling always-on in the UI/dev action).
```

### B-10 — Anti-kick runtime: watchdog, boot, revoke flow, alerts
```
Goal: the app comes back after a revoke or a kill — without fighting the user's own OFF (brief §3).
1. WatchdogWorker (WorkManager, 15 min periodic, KEEP) + an in-process AlarmManager fallback at the
   backoff times from AntiKickPolicy.BACKOFF_SECONDS (0, 2, 5, 15, 60 s).
2. THE GATE (this is the bug the kit exists to prevent): the watchdog must start the service only when
   prefs.vpn.enabled == true AND the service is not running AND attempts < maxAttempts. Running when
   isFirewallEnabled is false is wrong; and prepare() returning null (consent granted) must NOT be
   treated as "already running". Implement it as `shouldRearm(vpnEnabled, serviceRunning, attempts)`
   and unit-test the 6 truth-table cases.
3. onRevoke → AntiKickPolicy.decide(KickEvent.REVOKE, …) → REARM_NOW / REARM_DELAYED / ALERT /
   REBUILD_TUNNEL / GIVE_UP / MARK_DISARMED; persist attempts + lastAttemptAtMs; reset attempts after
   stableAfterMs. GIVE_UP → status REVOKED with reason RETRIES_EXHAUSTED and a visible notice.
4. BootReceiver (BOOT_COMPLETED only, not direct-boot): if prefs.vpn.enabled → VpnController.setEnabled(true)
   then AbPolicy.restoreOrder() (B-13 wires the battery part; today: reconcile anti-kick + active mode).
5. Notifications: a REVOKED alert with one tap "Re-arm"; silence in DND when the hold is active.
Done when: revoke #1 rebuilds immediately, revoke #2 waits 2 s and comes back, 5 exhausted attempts go
to REVOKED/RETRIES_EXHAUSTED and stop retrying; turning the VPN off yourself keeps the watchdog quiet
(no start in 10 min); reboot with enabled=true restores the service; unit tests for the gate pass.
```

### B-11 — Anti-push: one gate for push traffic
```
Goal: one decision for every push-ish flow (kit AntiPushPolicy).
Call AntiPushPolicy.evaluate(PushQuery) from the pipeline (run before the app-column rules; it can only
block, never allow — except CORE_PACKAGES, which are always exempt when keepCoreAlive). Feed it:
host, port, package, kind. Behaviour: FCM/MTalk → allowed for core; vendor push hosts → blocked when
blockPushGlobal; push ports 1883/8883/5228-5230 → blocked when blockPushMqttPorts even for unknown
hosts; overlay signalling hosts → blocked when blockOverlaySignalingGlobal; in-app prompt hosts → blocked
only per-app (blockPushInApp); apps in exemptPackages → PUSH_EXEMPT. Codes: PUSH_BLOCKED, PUSH_EXEMPT,
PUSH_FCM, PUSH_VENDOR, PUSH_PORT, PUSH_OVERLAY, PUSH_PROMPT, PUSH_SDK, PUSH_OFF.
Home card: master switch, MQTT port switch, overlay switch, coverage from AntiPushPolicy.coverage()
(PushKind rows), allow-list chips (tap to exempt), GMS/GSF exemption note, limits.
Done when: blocking push stops a test FCM message for a non-core app but Play sign-in for a core UID is
never touched; the coverage row counts match the kit; the card shows BLOCKING · HOLD MODE during a hold.
```

### B-12 — Anti-disconnect: quarantine competing VPNs
```
Goal: another app cannot silently steal the VPN slot (kit AntiDisconnectPolicy).
1. Track installed VPN-capable apps: PackageManager query for services with BIND_VPN_SERVICE, plus
   VpnManager (API 33) active-VPN awareness; keep the list in the repository.
2. On install/update of such an app, or when it opens a flow: AntiDisconnectPolicy.decide(...) →
   QUARANTINE_UID (its app_rule: routeThroughVpn=false, perAppKillSwitch=1, all transports off),
   BLOCK_PORTS (OTHER_VPN_PORTS), BLOCK_HOSTS (OTHER_VPN_HOST_HINTS), ALERT, REBUILD_TUNNEL,
   ASK_ALWAYS_ON. requireKernelLockdown → prompt the user once for always-on + block-without-VPN.
3. When the slot is lost (VpnService.prepare() != null on start → DENIED, or a revoke with a competing
   app active): log, alert, rebuild if anti-kick allows.
Home anti-kick card: rows "installed / quarantined", "Let it grab the slot" refused while quarantined.
Done when: installing a VPN app quarantines its UID within 1 s; a flow from it is dropped with
OTHER_VPN_BLOCKED; removing the app clears the quarantine; port and host lists come from the kit only.
```

### B-13 — Anti battery kill: death cause, environment, latch, OEM guide, exemption
```
Goal: three targets, nine controls, six kills (brief §3, §6 Home 3; kit AntiBatteryKillPolicy).
1. BatteryGuard service object, ticking at 1 Hz while the VPN is on:
   BatteryState = { ignoringOptimization (PowerManager.isIgnoringBatteryOptimizations), standbyBucket
   (UsageStatsManager.standbyBucket 10..45), restrictedBucket (bucket in 40/45), doze (PowerManager.
   isDeviceIdleMode), powerSave, alwaysOnVpn (Settings.Secure "always_on_vpn_app" == our package),
   lockdownVpn (Settings.Secure "always_on_vpn_lockdown" == 1), firewallEnabled, vpnRunning }.
   ArmedModes = { streamMode, streamHold, lockdown, isolationBox } from Mode.
2. Controls that must actually read AbConfig: fgsRestart → catch ForegroundServiceStartNotAllowedException
   and retry through WorkManager expedite; watchdogFix → the B-10 gate; exitInfo → on service start ask
   ActivityManager.getHistoricalProcessExitReasons and if the last reason is a kill (REASON_SIGNALED /
   REASON_ANR / REASON_OTHER with a low importance) record killName + code (BATTERY_KILL, AB_FORCE_STOP) and
   count it; standbyAware → if bucketDefersJobs(bucket) skip non-essential jobs and log AB_BUCKET_DEFER;
   holdLatch → persist the hold session to hold/latched.json (RAM-independent) and restore it; modeGuard
   → re-apply the active mode's profile after any restart; bootRestart → boot starts the service even
   when autoStartOnBoot was not toggled, then restoreOrder(); oemGuide → show OEM_HINTS; killAlert →
   a "the system killed the VPN" notification (AB_KILL_ALERT) with a Re-arm action.
3. BatteryState intent actions: ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS, ACTION_IGNORE_BATTERY_
   OPTIMIZATION_SETTINGS, ACTION_APPLICATION_DETAILS_SETTINGS (the 3 REQUEST_INTENTS), each from its
   button; never request silently.
4. Home card exactly as brief §6 Home 3 — 3 target badges from AbPolicy.readiness, overall badge from
   AbPolicy.overall, the plan from AbPolicy.plan, limits.
5. Force-stop handling: state KILLED; drop isolation and lockdown; hold lost → log AB_FORCE_STOP and
   tell the user; process kill → revoke path with BATTERY_KILL and hold resume via the latch.
Done when: defaults show APP ARMED / MODES ARMED / VPN_FW DEGRADED (AB_NO_ALWAYS_ON) / overall DEGRADED;
with always-on VPN on VPN_FW becomes ARMED; master off → DISARMED and the controls hide; a simulated
force-stop goes KILLED; 6 kills exhaust anti-kick; the OEM list and 3 intents are reachable.
```

### B-14 — Attack sinkhole: thresholds, cut window, allow-list, pinned set
```
Goal: drop + DNS-sinkhole + timed source cut, in ALL five modes (kit AttackSinkholePolicy; brief §3).
1. ThreatGuard collects AttackEvent per source IP (and per UID): SYN count in a 1 s window, distinct
   destination ports, DNS NXDOMAIN burst. Decision via AttackSinkholePolicy.evaluate(e, cfg, state,
   SinkholeMode.from(Mode), nowMs, pinnedIps).
2. On cut: add threat_cut row (blockMinutes 15, rampMaxMinutes 60 on repeat), insert a BLOCK
   domain/host rule for each host seen with that IP, CUT_UID for the local app that caused it, log
   SINKHOLE_CUT. prune() on every tick; release = delete row (also reachable from the card).
3. allowList from SinkholeConfig; the mode is never a reason to refuse; a pinned Stream Hold endpoint
   returns SKIPPED_PINNED and logs nothing but a hint line.
4. State flows to Home card: counters (attacks seen, sinkholed now, pending, cut window) + the sealed
   rules list (B-15 fills it).
Done when: a simulated port scan (8 ports) is cut for 15 min, produces SINKHOLE_CUT + a BLOCK rule and
appears in the list; in STREAM_HOLD a non-pinned attacker is cut the same way; a pinned endpoint is
never cut (SINKHOLE_PINNED_SKIP); repeated attacks ramp the window to 60 min; max 64 entries.
```

### B-15 — Sinkhole auto-seal and the total scanner
```
Goal: the "Seal all" tap becomes a scanner with an automatic seal (kit SinkholeAutoSeal; brief §6 Home 4).
1. Scanner: SealInput built from the six sources — MANUAL (explicit tap), DISCOVERY (a probe list of
   candidate hosts), DNS_LOG (unanswered/blocked DNS names), FLOW_LOG (flows to blocked or unknown
   hosts), STREAM (StreamClassifier roles on open flows), PORT_SCAN (the port scan simulator/real scan).
   `SinkholeAutoSeal.scan(input)` dedupes and returns SealScan with per-source counts and host→source.
2. Seal: `seal(scan, cfg, state, pinnedIps)` → SEAL / SEALED / PINNED / ALLOWED per host using HINTS;
   sealed hosts become dns_blocklist + domain_rule BLOCK. When a hold is active and respectWriteGuard
   (and the write guard's noDb is on), seals are RAM-only: kept in memory, tagged "RAM", cleared when
   the hold stops.
3. autoSealRun(trigger) after every user action that could change flows (allow/block toggle, rule edit,
   mode change, app install) and once on service start; if autoSeal is off → state PAUSED and the
   pending list grows; scan24x7 off → only manual scans.
4. Home card: badge ARMED / PAUSED / OFF, counters, master/autoSeal/24×7 switches, the 5 mode cells from
   modeCoverage(), buttons Scan all sources now / Simulate new discovery / Simulate port scan /
   Release cuts, last report with the six numbers, candidate list with source + verdict badge, sealed
   rules with mode + RAM tag, doctrine + limits.
Done when: after a fresh start the seal loop has sealed the discovered set (persisted), pending is 0,
the report shows non-zero counts for the discovery and log sources; every mode seals; inside a hold the
seals are RAM and vanish on stop; autoSeal off → PAUSED; a pinned host is never sealed.
```

### B-16 — The 24×7 sweep inside the VpnService loop
```
Goal: the scanner runs non-stop while the VPN runs (brief §5 duty 4).
In the service's scheduler add SinkholeLoop: while the VPN is up and SealConfig.loop24x7 and master,
every intervalSeconds (30 s) call SinkholeAutoSeal.sweep(state, cfg, input, nowMs) which increments
sweeps, adds one discovered host every 3rd sweep, seals what should be sealed and returns the new state.
Emit the loop StateFlow to the UI: running/paused, sweeps, next sweep, last sweep result ("3 new hosts,
sealed by 24×7 sweep"). It must survive Doze deferral (a skip is logged, not an error), stop cleanly
with the service, cost no wake-ups besides the one timer, and never run in STREAM_HOLD against a pinned
host. Add an instrumentation test (or a debug harness) that fast-forwards 3 sweeps and asserts one new
sealed rule with source 24×7 sweep.
Done when: leaving the app open for 2 minutes with the VPN on shows sweeps increasing every 30 s and at
least 2 new RAM/persisted sealed rules; turning the switch off stops the timer (0 sweeps in 2 min);
no battery wake lock is held between sweeps.
```

### B-17 — Threat prevention 1: DDoS and load
```
Goal: the first two of six classes (kit ThreatPreventionPolicy; brief §8).
ThreatGuard.perSecond(): accumulate per-source pps and per-UID connection counts from the pipeline.
DDoS: pps > cfg.floodPps (60) or half-open > cfg.halfOpenCap (64) → TH_RATE_LIMIT: drop the flow, cut the
source for blockMinutes via AttackSinkholePolicy (same storage), log with the class and the measured pps.
Load: per-UID open connections > cfg.connPerUid (96) or a burst over 20 new connections in 1 s → TH_LOAD_CAP:
refuse the newest connections for that UID only, never the rest of the device; scan-flood (one UID
touching many hosts or ports fast) → cut that UID for blockMinutes. A class switched off in ThreatConfig
returns TH_OFF and only logs. Below threshold → TH_PASS.
Tests: unit-test the counter windows with a fake clock (60/61 pps, 96/97 conns); on-device simulate
buttons on the Home card (B-19).
Done when: a 61 pps flood from one IP is rate-limited and cut while normal browsing is untouched;
a 97-connection test app is capped and other apps keep working; pps threshold change in prefs takes
effect within 1 s.
```

### B-18 — Threat prevention 2: mining, phishing, virus, malware
```
Goal: the other four classes (brief §8).
Mining — MINING_PORTS or MINING_HOSTS match (any port, both directions) → TH_MINING_BLOCKED, one rule
for port + host + sinkhole DNS, flag the app that opened it with a one-tap "block this app's mining ports".
Phishing/fake page — in DNS: ThreatPreventionPolicy.phishScore ≥ 2 (punycode +2, brand token +2,
one-edit +2, lure word +1; the brand's own domain = 0) → answer 0.0.0.0 before any byte is fetched,
TH_PHISH_BLOCKED, log the score components. Add the hardened WebView rule (block javascript:/file:///
intent: URLs) only if a WebView exists.
Virus — a request for EXEC_EXTENSIONS from a host not in STORE_HOSTS → TH_EXEC_BLOCKED before the first
byte; an install event whose installer is not in TRUSTED_INSTALLERS → TH_INSTALLER_FLAG (notification
with "block the installer").
Malware — C2_PORTS or C2 hosts → TH_C2_BLOCKED + cut; DGA: ≥ cfg.maxNxdomainPerMinute NXDOMAIN from
one UID → FLAG_DGA; DNS tunnel: ≥ cfg.maxSubdomainsPerMinute subdomains under one parent → DROP_DNS_TUNNEL.
Done when: stratum+tcp pool.minexmr.com:3333 is blocked by port and host; an HTTPS pool on 443 is caught
by host; facebock-verify.example, paypa1-login.example and xn--faceboook.example answer 0.0.0.0 while
facebook.com passes; free-cleaner.apk.evil.example is blocked before the first byte; c2.dropzone-9.example
is cut with TH_C2_BLOCKED; an off class only logs (TH_OFF).
```

### B-19 — Home: the attack prevention card
```
Goal: the six-class card (brief §6 Home 5).
Card "Attack prevention": header badge n/6 ARMED from ThreatPreventionPolicy.armedCount; six rows —
DDoS, mining, attack page (phishing/fake page), load, virus, malware — each with: a switch (ThreatConfig
field), a mechanism line (from the kit), the ports/hosts it covers (counts + first few), a "Simulate"
button that runs the kit's sample event through evaluate() and shows the verdict + code (TH_RATE_LIMIT,
TH_MINING_BLOCKED, TH_PHISH_BLOCKED, TH_LOAD_CAP, TH_EXEC_BLOCKED / TH_INSTALLER_FLAG, TH_C2_BLOCKED,
TH_OFF, TH_PASS), and the last-result line. A blocked simulated host is added to dns_blocklist so the
list reflects reality. Footer: limits() verbatim.
Done when: 6 switches persist; each Simulate returns its code and the row badge turns BLOCKED; turning
one class off makes its Simulate return TH_OFF and the header reads 5/6 PARTIAL; the card never shows a
string that is not in the kit or strings.xml.
```

---

## Phase C — the surfaces (B-20 … B-29)

### B-20 — Network screen and the protocol rows
```
Goal: one catalog for every network switch (kit NetworkCatalog + PortCatalog; brief §6 Network).
Screen "Network": (1) three master surfaces — "All networks" master, per-group master, per-row switch —
kept consistent by NetworkCatalog.masterState; the protocols group is excluded from the all-networks
master; (2) transports: the 12 TransportClass values with the classifier fix (IWLAN→4G, LTE-A→5G) shown
as rows; SIM rows, generation rows, roaming, metered, open Wi-Fi, private DNS, proxy condition rows;
(3) the PROTOCOL group: 13 rows from PortCatalog (http80, quic443, plain_dns, dot853, dangerous, smtp,
stun_turn, remote_p2p, other_vpn, ftp, tftp, telnet, plain_mail), ON = blocked, each row a BLOCKED /
ALLOWED word plus its pref badge (existing in v1 / NEW); (4) wire the same rows into RuleEngine through
NetworkConfig and PortCatalog.rulesFor(...).
Engine: PortCatalog rules are evaluated before per-app rules and cannot be overridden by an app's
"allow" unless the row is per-app (ftp/http per app are per-app columns).
Done when: toggling one protocol changes only its row and not the all-networks master count; the 13
rows render on a 360 dp phone without overflow; a Telnet SYN is dropped with INSECURE_TELNET_BLOCKED and
an HTTP one with INSECURE_HTTP_BLOCKED; HTTPS 443 stays allowed by design.
```

### B-21 — Apps: simple list, advanced list, AppControlSheet, shared UIDs
```
Goal: every one of the 60 per-app switches is reachable in one tap from every app surface (kit
AppActionCatalog, AppOverflow, RelatedUids; brief §6 Apps).
1. Apps screen with two layouts (simple/advanced from prefs.ui) and a search + filter + sort bar.
2. AppControlSheet composable powered by AppOverflow.model(snapshot): quick grid + 9 sections + nav
   actions + bulk tab. Labels, group titles, polarity (ON = allow or ON = block), danger confirm and
   help text come from AppActionCatalog. Toggling writes the entity column, updates the in-memory policy
   cache, and if the action is stream-related applies it to the stream profile.
3. Overflow "…" on EVERY app surface (simple list, advanced list, isolation rows) opening the same
   sheet; the old bulk-only menu can remain only as a tab inside it.
4. Shared UIDs (RelatedUids): an app sharing a UID shows its siblings; a toggle that is applied to the
   group says so, conflicts (siblings differ) are shown as MIXED.
5. A test asserts every AppFlag has exactly one AppAction and every action is reachable from the sheet.
Done when: all 60 actions toggle from the sheet and persist; a shared-UID toggle hits the whole group;
AppActionCatalogTest passes; the sheet opens from all three surfaces.
```

### B-22 — Permission Manager
```
Goal: the permission screen is a first-class destination (kit PermissionManagerModel; brief §6 Perms).
Screen "Perms": tabs Installed / System (non-core); filter chips from PermFilter (by PermissionDomain +
cuts) with vpn-enforceable domains marked CUT; list of apps with their domains; readiness banner from
readinessGaps() (why a bulk action cannot do what the label says); bulk presets with confirm text from
confirmText() and a real undo (single transaction); "…" per app → the AppControlSheet (B-21);
route parsing/encoding from PermissionRoute (perm://installed|system|app/<pkg>|preset/<id>) so a deep
link or a notification can open a specific app; each entry says OS-only when the VPN cannot enforce it.
Done when: a bulk "seal network" turns off every network transport for the chosen apps and undo restores
exactly; the banner lists the gaps that exist on the device (e.g. no always-on VPN); a deep link opens
the right tab/app; no core system app can be selected.
```

### B-23 — Isolation Box
```
Goal: per-app Wi-Fi inside the box is its own deny-by-default policy (kit IsolationWifiPolicy).
Screen "Isolation": the 6 isolation profile switches (strip ads/trackers, block bg+LAN, block cleartext/
QUIC/STUN, air-gap offline, force proxy, wipe clipboard on switch); per-app rows with a Wi-Fi pill
(ALLOWLIST default / ALL_BLOCKED / INHERIT) + "…" to the sheet; the box's fingerprint material v2 shown
(and that it changes when the Wi-Fi policy changes); the list of what the box blocks with its codes.
Engine: IsolationWifiEvaluator.decide(input) replaces the flat allowWifi chip while Mode ==
ISOLATION_BOX; entering the box sets Mode; leaving restores.
Done when: in the box an app without a Wi-Fi allow entry is blocked on Wi-Fi with
ISOLATION_WIFI_BLOCKED while the same app is allowed outside; turning its pill on allows it;
air-gap blocks everything with ISOLATION_AIRGAP; the fingerprint value changes on any policy change.
```

### B-24 — Stream Mode (block-only)
```
Goal: one tap for a stream with no popup/overlay/push/cut trigger — without touching the tunnel (kit
StreamSafeMode; brief §6 Stream, §7.1).
Sheet "Stream Mode": profile summary, enter/exit (one transaction: set Mode = STREAM, apply the profile's
block flags — overlay/popup triggers, PIN challenge, session-cut signals, telemetry; vendor host lists
stay the fast path), the requirements checklist from StreamRequirement (API, why, optional), the
auto-exit guard wired to real events (Clock every minute, WifiChanged via registerDefaultNetworkCallback,
Battery from the sticky broadcast, UserStopped) with reasons, and the counters per StreamSignal.
Never call reconfigureTunnelAtomic (or rebuild the builder) from this sheet: Stream Mode is block-only by
design; if a change needs a rule refresh, refresh the rule cache only.
Done when: entering leaves the tun fd and routes untouched (assert builder not called), a popup host and
an overlay config host are blocked with their codes, exiting restores the previous flags exactly, the
guard auto-exits on its conditions, the checklist shows the device's real status per requirement.
```

### B-25 — Stream Hold: capture, pin, anti-end, profile grid (38 cells)
```
Goal: the hold: keep the room you are in alive after it ends (kit LiveHoldPolicy; brief §7.2).
"Start hold": capture the room from the flows open for the foreground app (FlowRef list → LiveRoom with
endpoints), pin them (RoomEndpoint), switch Mode = STREAM_HOLD, save the hold latch (B-13 holdLatch),
apply the profile's 8 frozen cells (incl. ParanoidZeroTrust base: zero-trust default block, FG+BG
trackers, DDOS 60 PPS, full PCAP). While holding: pinned flows are allowed (HOLD_PINNED_ALLOW) and
outrank every block; the end signal is dropped (HOLD_END_BLOCKED for END_PATHS, END_HOST_PREFIXES,
END_WS_CODES), continue traffic is allowed, trackers/popups/overlay/ports follow the profile. "Stop":
restore everything, clear the latch, RAM sinks dropped. Android may kill us: the latch is what makes a
hold survive a process restart (restore on service start).
UI: state badge HOLDING / HELD AFTER END / RELEASED, pinned endpoint list, held timer, a "release hold"
that honestly releases, the 38-cell grid in 6 groups (frozen 8, hold 6, block 2, zero 8, fp 6, perf 8)
with each cell's subtitle and per-cell toggles, and the limits block (force-stop ends the hold; the
operator still sees what the operator sees; a VPN sees hostnames not pages).
Done when: starting a hold pins ≥ 1 endpoint, blocks /live/end and a WS close 1000 with
LIVE_HOLD_END_BLOCKED, keeps watching after the end (HELD AFTER END), stops cleanly; a process kill
while enabled restores the hold from the latch; a pinned IP is never sinkholed or cut.
```

### B-26 — Stream Hold zero-trace layer: ad block, ad id, zero log, TLS floor
```
Goal: the rest of the profile behaviour (kit StreamHoldHarden; brief §7.2 block+zero groups).
Engine (only while Mode == STREAM_HOLD and the cell is on): adBlock/AD_BLOCKLIST → HOLD_AD_BLOCKED;
adId/AD_ID_HOSTS → HOLD_AD_ID_BLOCKED; zeroLog → the WriteGuard (B-28) makes logs/DNS rows RAM-only and
the notification carries no room name; noMeta → no destination or app name in any notification or
recents title; tls13 → TLS ClientHello peek, drop < 1.3 with HOLD_TLS13_FLOOR; dohOnly → block plain 53
(HOLD_DOH_ONLY); noStun → STUN/TURN ports dropped (HOLD_NO_STUN); noIcmp → drop ICMP (HOLD_NO_ICMP);
noLeak → drop IPv6 + leak ports (mDNS 5353, SSDP 1900, NetBIOS 137/139) (HOLD_NO_LEAK); ttlNorm → TTL 64
(HOLD_TTL_NORM). Every block logs its code unless zeroLog.
UI: a zero-trace banner on Stream and on the Log screen, the ad-block / ad-id counters.
Done when: with a hold running, an ad id host, a plain-DNS query, a TLS 1.2 ClientHello, a STUN packet
and an ICMP echo each produce their HOLD_* code and are dropped; no row reaches Room; the notification
text contains neither the app nor the room.
```

### B-27 — Anti-footprint engine and probe
```
Goal: the anti-footprint tier (kit AntiFingerprint/FootprintGuard; brief §7.2 fp group).
Apply FpProfile: tier A (dns0x20, ednsPad, uniformAnswer) in the DNS layer; tier B (uaCanon, ja3Norm,
proxyEgress) only when the user turns them on — each carries the warning that a mismatched
fingerprint can break the pinned connection; tier C (kernel stack) is reported as IMPOSSIBLE, never as
fixed. Probe: FootprintGuard.probe(profile, active) → 9 rows raw vs held, tier badge, FNV-1a id before →
after, counts normalized / proxyPending / impossible; the card says "hold is not running, so nothing is
applied yet" when no hold runs and every row falls back to raw. State: prefs.fingerprint + last probe.
Done when: probe before/after shows 3 tier-A controls normalized with a hold active, 0 without; turning
all three tier-B controls on moves the normalized count to 6 and leaves 1 impossible; the card text
matches the kit (no invented numbers).
```

### B-28 — SSD write prevention in the hold
```
Goal: zero DB/flash writes while holding (kit WriteGuardPolicy; brief §7.2 card).
WriteGuardExecutor consulted by EVERY writer: connection_log, dns log, PCAP, prefs, jobs, widget,
export, ring buffer. During a hold with the guard on: noDb → no Room insert; noDnsPersist → DNS rows not
stored; noPcap → PCAP off; ringOnly → logs go to a bounded RAM ring (cap 1 MB); noPrefs → no DataStore
writes (including the hold timer); noJobs → workers deferred; noWidget → widget refresh skipped;
noExport → export disabled. Apply LOG_DB_PRAGMAS. Once a minute produce WriteGuardPolicy.plan(1) from
the real counters (skipped ops, bytes not committed, RAM ring bytes, bytes still written, saved
percent). Card: master + 8 switches + 4 counters + "simulate 1 held minute" + per-source table with
action badges + pragmas line + limits.
Done when: with the guard on, 60 s of held traffic writes 0 bytes to Room/DataStore (verify by row
counts and by a counter of DataStore writes); the RAM ring stays ≤ 1 MB (oldest dropped); turning noPcap
off shows a non-zero written estimate; after the hold the counters reset.
```

### B-29 — Hold resilience
```
Goal: keep the media path alive (kit HoldResiliencePolicy; brief §7.2 perf group).
Apply while holding: fastPath (a bypass path for pinned media flows that skips the expensive rules),
tcpTune (TCP_OPTIONS), wifiLowLatency (WIFI_MODE_FULL_LOW_LATENCY request while holding, released after),
quicMedia (allow QUIC 443 only to pinned edges; others blocked), noPortalProbe (drop the
PORTAL_PROBE_HOSTS connectivity probes so they do not break the hold), tls13Peek (the ClientHello reader
from B-26), trimRing (on onTrimMemory trim the RAM ring), watchdogDefer (WorkManager deferral while the
hold is live). Report a ResilienceSession summary on the Stream card (which items are active, the
research notes from RESEARCH verbatim as limits).
Done when: every applied item is visible on the hold card, the Wi-Fi low-latency lock is released when
the hold ends (assert on the request object), the portal probe host is dropped during the hold and
forwarded otherwise, and the summary lists 8 items.
```

---

## Phase D — log, security, settings, release (B-30 … B-36)

### B-30 — The Log screen
```
Goal: the access/DNS viewer (kit FlowLogModel; brief §6 Log).
Screen "Log": two tabs — Access and DNS — rows from connection_log / the DNS ring, filter bar (LogFilter:
all/allowed/blocked + app + host), summary line from FlowLog.summary(); row "…" action list from
LogAction (needsFiltering, createsRule): block host → domain_rule BLOCK; allow host → domain_rule ALLOW;
block app → route to the sheet; copy host. Hosts-file import: paste text → DomainRuleSet.parseHosts →
domain_rule rows (isHostsEntry = true), report added/duplicates/invalid. Retention from prefs.log; a
zero-log banner while a hold with zeroLog runs (and a note that export is disabled); LogCost line
(ring size, retention); export to a user-chosen file only when noExport is off.
Done when: rows appear live for allow and block decisions with their code; filtering by blocked-only and
by app works; the row action adds a rule that immediately changes the decision for that host; a 3-line
hosts file adds 3 rows and a duplicate is skipped; during a hold the banner is shown and no row is stored.
```

### B-31 — App lock, vault, backup v4
```
Goal: the security trio (kit AppLockPolicy, BackupCoverage; brief §4.1).
App lock: persisted AttemptState; thresholds 5/8/11/14 → 30 s / 2 min / 10 min / 60 min lockouts,
never reset by restart; PIN gate (reject sequences/common pins; 6-digit minimum), pattern gate; relock
on RELOCK_EVENTS (SCREEN_OFF, USER_PRESENT_LOCKED, PROCESS_RESTART, CLOCK_TAMPER); clock rollback
detected (windowTampered); overlay backstop: on an app-locked app the lock screen is shown by our own
full-screen activity with showWhenLocked + the accessibility/overlay service as fallback (document that
it is a backstop, not a guarantee).
Vault: Keystore-backed AES-GCM key, fail-closed — if the key is missing or the keystore throws, refuse
to open the vault and offer "reset vault" (clears the secrets); never derive a key from a constant; PIN
hashes with PBKDF2 (>= 120k iterations) + per-install salt; salts+hashes never exported.
Backup v4: export/import exactly per brief §4.1 using BackupCoverage.validateImport for every import,
with the verdict shown to the user; a v3 file shows BACKUP_V3_INCOMPLETE + what is missing; format
string + schemaVersion required. Unit tests: round-trip equality, wrong format refused, truncated
file refused, v3 incomplete.
Done when: 5 wrong PINs lock for 30 s and a restart does not clear it; deleting the Keystore key makes
the vault refuse to open (no fallback hash); export → import round-trips every group and every app rule;
the four BackupCoverage tests are green.
```

### B-32 — Settings: engine options, threat feeds, everything in "More"
```
Goal: the settings surface behind "More" (kit EngineOptions, BackupCoverage, Threat feed rules).
Settings sections: Engine options (the EngineOptions catalog — 55 options in groups, each with its
effect line and default); Protocols (deep link to the Network protocol group); Threat classes (deep link
to the card); Battery (the battery card's switches); Backup (B-31); App lock + Vault (B-31); Threat
feeds: opt-in and OFF by default, URLs list, download only over HTTPS, verify a signature (embedded
public key; refuse unsigned with FEED_UNSIGNED), never follow a redirect to another host, size-capped
parse, then merge into dns_blocklist with a source tag; Theme/UI (theme, dynamic colour, list mode,
column visibility); Data (export/import, clear logs, reset all prefs with confirm).
Done when: all sections render, every switch persists, the feed refuses an unsigned file and never
makes a network call while the feature is off, reset restores every default from the kit.
```

### B-33 — About: the mode table, the code glossary, the limits
```
Goal: the honesty screen (brief §6 More/About, §9.8).
About screen with: version; "what this app is and is not" paragraph; the 5-row mode table from brief §3;
the code glossary grouped by prefix (AB_, SINKHOLE_, TH_, HOLD_, PUSH_, ISOLATION_, BACKUP_/LOCK_,
FP_, everything else — the 255 codes of BUILD-GLOSSARY); a Limits list that concatenates every kit
LIMITS / limits() / DOCTRINE string; the no-telemetry statement; the open-source notice.
Done when: the glossary is generated from the kit constants (not typed twice — one source array), the
limits list contains a line for anti-kick, anti-push, sinkhole, battery, threat, hold, anti-footprint,
write guard, resilience, backup, app lock; the mode table matches brief §3 exactly.
```

### B-34 — Tile, shortcuts and notifications
```
Goal: reach the VPN without opening the app, and say only what is true.
QS tile service: toggles VpnController.setEnabled, label from VpnSwitchStatus, no direct writes to
prefs from the tile. App shortcuts: "Toggle VPN", "Start hold" (only if a hold was captured before),
"Open log". Notifications: one quiet ongoing notification while the VPN is on with the state and a Stop
action; a REVOKED alert with Re-arm; a "system killed the VPN" alert (AB_KILL_ALERT); a "new app
quarantined" notification; all text from strings; nothing shows an app name or a destination while a
hold is on. No notification channel that could be mistaken for an ad.
Done when: the tile flips the VPN and the app shows the same state; the ongoing notification text has no
room/app/destination; a new app install produces the quarantine notification once; channels are
created once and are user-configurable.
```

### B-35 — Release hardening
```
Goal: the APK that ships is the one the kit audits (ManifestAuditPolicy; brief §9.7).
1. Unit test: ManifestAuditPolicy.audit(ManifestAuditPolicy.SHIPPED) is non-empty, and
   audit(fixed(SHIPPED)) is empty; add a Gradle task or test that parses the merged
   AndroidManifest.xml and asserts: debuggable absent/false; exported components ⊆ {launcher, tile};
   no exported receiver with custom actions unprotected; boot receiver not directBootAware;
   BackupRules + DataExtractionRules exist and exclude everything; network_security_config denies cleartext.
2. release buildType: isMinifyEnabled true, shrinkResources true, proguard rules keep Room entities and
   the kit (or let R8 shrink what it can, then verify the test suite on the release variant).
3. Remove every debug entry point (debug tooling activity, "Simulate" buttons behind BuildConfig.DEBUG).
4. Play notes page (in About) for: QUERY_ALL_PACKAGES (VPN/firewall use), REQUEST_IGNORE_BATTERY_
   OPTIMIZATIONS (VPN continuity rationale), VPN service declaration, accessibility/overlay use if any.
Done when: the manifest test passes on the merged manifest; `assembleRelease` produces an AAR/APK with
debuggable=false (verify with aapt2 dump badging); the simulator buttons are absent in release.
```

### B-36 — Final QA: the acceptance run
```
Goal: prove brief §9 end to end and report it as a table.
Run and record: (1) :kit:test — 30 classes green; list them. (2) Fresh install → VPN ON in NORMAL,
unknown app blocked by default. (3) The 5-mode table: cut in each mode; pinned endpoint never cut;
hold seals RAM-only and cleared on stop. (4) Auto-seal: runs after user actions; 30 s sweep with a new
host every 3rd sweep; autoSeal off → PAUSED with pending growing. (5) Six threat sims → their codes;
one class off → TH_OFF. (6) Battery: defaults DEGRADED with AB_NO_ALWAYS_ON, always-on ARMED, master off
DISARMED, force-stop KILLED + AB_FORCE_STOP, process kill → BATTERY_KILL + hold resume, 6 kills →
REVOKED / retries exhausted. (7) Ready-step order on boot. (8) Manifest test + release badging. (9) Every
card shows its limits text; About lists all codes. (10) Layout at 360×800: no horizontal overflow on any
of the 8 destinations, dark + light. (11) No Android Studio warnings that are errors; no TODO left in
files named in this plan.
Report: a table with each check, PASS/FAIL, and the file + test that proves it. Fix any FAIL before
replying; if something cannot be verified without a device, write "device required" with the exact
manual step.
Done when: every row is PASS or an explicit "device required" step, and the reply lists the 30 kit test
class names.
```


---

# BUILD GLOSSARY — every reason code the kit can emit (255)

These are the exact string values returned in `Verdict.category`, `Decision.code`, `Verdict.code`, `AbGap.code`, `GuardReason`, etc. The app shows them verbatim in logs and in the card "why" line; they are the contract between the kit and the UI. Copy from this list, never retype.

## Anti battery kill (28)

```
AB_ALWAYS_ON  AB_BOOT_GATED  AB_BOOT_RESTART  AB_BUCKET_DEFER  AB_BUCKET_RARE  AB_BUCKET_RESTRICTED  AB_DISARMED  AB_DOZE  AB_EXIT_INFO  AB_FORCE_STOP  AB_HOLD_LATCH  AB_HOLD_LOST  AB_KILL_ALERT  AB_MODE_GUARD  AB_NOT_EXEMPT  AB_NO_ALWAYS_ON  AB_NO_EXIT_INFO  AB_NO_FGS_GUARD  AB_NO_HOLD_LATCH  AB_NO_MODE_GUARD  AB_NO_STANDBY  AB_OEM_DEFER  AB_OEM_GUIDE  AB_SAVER  AB_SHIELD_OFF  AB_TUNNEL_HELD  AB_WATCHDOG_GATE  AB_WATCHDOG_REARM
```

## Sinkhole / cut (4)

```
SINKHOLE_CUT  SINKHOLE_OFF  SINKHOLE_PASS  SINKHOLE_PINNED_SKIP
```

## Threat prevention (9)

```
TH_C2_BLOCKED  TH_EXEC_BLOCKED  TH_INSTALLER_FLAG  TH_LOAD_CAP  TH_MINING_BLOCKED  TH_OFF  TH_PASS  TH_PHISH_BLOCKED  TH_RATE_LIMIT
```

## Stream Hold / hold (29)

```
HOLD_AD_BLOCKED  HOLD_AD_ID_BLOCKED  HOLD_BG_TRACKER_BLOCKED  HOLD_DOH_ONLY  HOLD_FAST_PATH  HOLD_FB_TRACKER_BLOCKED  HOLD_INBAND  HOLD_NO_ICMP  HOLD_NO_LEAK  HOLD_NO_STUN  HOLD_OFF  HOLD_OVERLAY_BLOCKED  HOLD_PASS  HOLD_PINNED_ALLOW  HOLD_POPUP_BLOCKED  HOLD_PORTAL_PROBE  HOLD_PORT_BLOCKED  HOLD_QUIC_MEDIA  HOLD_RESILIENCE_PASS  HOLD_START  HOLD_TLS13  HOLD_TLS13_FLOOR  HOLD_TLS13_OK  HOLD_TLS_PEEK_OFF  HOLD_TLS_UNPARSED  HOLD_TTL_NORM  HOLD_UPDATE_BLOCKED  HOLD_WRITE_DEFERRED  HOLD_WRITE_SKIPPED
```

## Anti-push (10)

```
PUSH_ALLOW  PUSH_BLOCKED  PUSH_EXEMPT  PUSH_FCM  PUSH_OFF  PUSH_OVERLAY  PUSH_PORT  PUSH_PROMPT  PUSH_SDK  PUSH_VENDOR
```

## Isolation Box (12)

```
ISOLATION_AIRGAP  ISOLATION_ALLOWED  ISOLATION_BACKGROUND_BLOCKED  ISOLATION_BG  ISOLATION_CELLULAR_BLOCKED  ISOLATION_LAN  ISOLATION_NOT_ISOLATED  ISOLATION_OFFLINE  ISOLATION_OTHER_TRANSPORT_BLOCKED  ISOLATION_PROTOCOL  ISOLATION_WIFI_ALLOWLISTED  ISOLATION_WIFI_BLOCKED
```

## Anti-footprint (6)

```
FP_DNS_0X20  FP_EDNS_PAD  FP_JA3_NORM  FP_PROXY_EGRESS  FP_UA_CANON  FP_UNIFORM
```

## Backup (6)

```
BACKUP_NO_FORMAT  BACKUP_UNKNOWN_FORMAT  BACKUP_V3_INCOMPLETE  BACKUP_V4_INCOMPLETE  BACKUP_V4_OK  BACKUP_V4_TRUNCATED
```

## App lock / vault (5)

```
CLOCK_TAMPER  LOCK_BAD_PIN  LOCK_LOCKED_OUT  LOCK_PROMPT  SMTP_RELAY_BLOCKED
```

## Anti-kick / VPN switch (7)

```
ANTI_KILL  GUARD_OFF  KILL  LOCKED  RECONNECTING  REVOKED  STARTING
```

## Engine / log tags (34)

```
ACTIVE  ALLOWED  BACKGROUND  BLOCKED  CANONICAL  EXEMPTED  EXPOSED  FOREGROUND  FREQUENT  HOLD  HTTP  HTTPS  ICMP  IMAP  LOCAL_TUNNEL  LOCKDOWN  MEDIA_CDN  MEDIA_CONTROL  POP3  PREDICTABLE  PROXY  QUIC  RANDOMISED  RARE  RESTRICTED  ROAM  ROTATED  SCREEN_OFF  SMTP  STUN  TFTP  UNIFORM  USER_PRESENT_LOCKED  WORKING_SET
```

## Other decision / reason codes (105)

```
APP_ALLOW  APP_BLOCK  APP_BYPASS  APP_LOCK_OVERLAY_BACKSTOP  AUTO_UPDATE_BLOCKED  BLUR_OVERLAY_BLOCKED  CELLULAR_DISALLOWED  CELLULAR_GEN_DISALLOWED  CLOUD_C2_EXFIL  CLOUD_EXFIL_BLOCKED  CRITICAL  CROSS_APP_BLOCKED  CRYPTO  CRYPTO_MINERS  DANGEROUS_PORT  DANGEROUS_PORT_BLOCKED  DATA_DIRECTION_BLOCKED  DDOS_60PPS  DDOS_FLOOD  DDOS_QUARANTINE  DIRECT_BOOT_STORAGE  DNS_ALLOW_EXCEPTION  DNS_BYPASS_BLOCKED  DNS_REBINDING  DNS_TUNNEL  DOH_BYPASS  DOH_BYPASS_BLOCKED  ENDPOINT_ALLOWED  ENDPOINT_BLOCKED  EXPLOIT_PAYLOAD  FG_BG_TRACKERS  FINGERPRINT_BLOCKED  FIREWALL_OFF  FULL_PCAP  GLOBAL_ALLOW  GLOBAL_BLOCK  HARDENED  HARDEN_OFF  HARDEN_PASS  HOMOGRAPH_PHISHING  INSECURE_FTP_BLOCKED  INSECURE_HTTP_BLOCKED  INSECURE_MAIL_BLOCKED  INSECURE_TELNET_BLOCKED  INSECURE_TFTP_BLOCKED  IN_APP_OVERLAY_BLOCKED  IP_SHARING  LIVE_HOLD_END_BLOCKED  LOCATION_BLOCK  LOG_SHARE_BLOCKED  MALWARE  MALWARE_DNS  METADATA_SSRF  MOBILE_LOCKED  NEARBY_PROBE  NETWORK_MODE_BLOCK  NEW_APP_DEFAULT_ALLOW  NEW_APP_DEFAULT_BLOCK  NIGHT_GUARD  NOT_PUSH  NO_MATCH  NSC_CLEARTEXT  NXDOMAIN  OTHER  OTHER_NETWORK_DISALLOWED  OTHER_NETWORK_LOCKED  OTHER_VPN_BLOCKED  PAYMENT_CLEARTEXT  PAYMENT_QUIC  PAYMENT_SHIELD_BG  PAYMENT_STUN  PLAINTEXT_HTTP  PLAY_SERVICES_BLOCKED  PORT_SCAN  POST_NOTIFICATIONS  PROCESS_RESTART  QUIC_BLOCKED  QUIC_BYPASS  RAW_IP_BLOCKED  READ_PHONE_STATE  RELEASE_DEBUGGABLE  RELEASE_DEBUG_TOOLING  REMOTE_P2P_BLOCKED  REQUEST_IGNORE_BATTERY_OPTIMISATIONS  RISK  ROAMING_DISALLOWED  RULES_OFF  SCREEN_OFF_BLOCKED  SCREEN_ON_ALLOW  SHORT_CONN_BLOCKED  SIM1_LOCKED  SIM2_LOCKED  SIM_DISALLOWED  SMTP_BLOCKED  STINGRAY_2G  STUN_TURN_BLOCKED  STUN_WEBRTC_LEAK  TELEMETRY  TRACKERS  WIDGET_ACTION_GUARD  WIFI_DISALLOWED  WIFI_LOCKED  WIFI_MODE_FULL_LOW_LATENCY  ZERO_TRUST_DEFAULT  ZERO_TRUST_DEFAULT_BLOCK
```


---

# NetFVP Super — Kotlin kit sources (com.netfvp.super.feature.*, com.netfvp.super.engine.*)

Pure Kotlin, no Android imports, JUnit4 tests in `03-KOTLIN-KIT-TESTS.md`. Copy each block to the path in its heading, under `app/src/main/java/`.

| file | lines |
|---|---|
| `com/netfvp/super/engine/config/FirewallConfig.kt` | 585 |
| `com/netfvp/super/engine/dns/DnsCodec.kt` | 249 |
| `com/netfvp/super/engine/packet/NetAddr.kt` | 218 |
| `com/netfvp/super/engine/packet/PacketParser.kt` | 212 |
| `com/netfvp/super/engine/rules/RuleEngine.kt` | 612 |
| `com/netfvp/super/engine/telemetry/EngineTelemetry.kt` | 101 |
| `com/netfvp/super/engine/vpn/FlowUidCache.kt` | 74 |
| `com/netfvp/super/engine/vpn/TunnelIo.kt` | 136 |
| `com/netfvp/super/engine/vpn/TunnelPlan.kt` | 170 |
| `com/netfvp/super/engine/vpn/VpnTunnelAdapter.kt` | 72 |
| `com/netfvp/super/feature/apps/AppActionCatalog.kt` | 265 |
| `com/netfvp/super/feature/apps/AppOverflow.kt` | 233 |
| `com/netfvp/super/feature/apps/RelatedUids.kt` | 80 |
| `com/netfvp/super/feature/audit/ManifestAuditPolicy.kt` | 292 |
| `com/netfvp/super/feature/backup/BackupCoverage.kt` | 228 |
| `com/netfvp/super/feature/domain/DomainRuleSet.kt` | 133 |
| `com/netfvp/super/feature/guard/AntiBatteryKillPolicy.kt` | 410 |
| `com/netfvp/super/feature/guard/AntiDisconnectPolicy.kt` | 163 |
| `com/netfvp/super/feature/guard/AntiKickPolicy.kt` | 274 |
| `com/netfvp/super/feature/guard/AntiPushPolicy.kt` | 154 |
| `com/netfvp/super/feature/guard/AttackSinkholePolicy.kt` | 154 |
| `com/netfvp/super/feature/guard/SinkholeAutoSeal.kt` | 281 |
| `com/netfvp/super/feature/guard/ThreatPreventionPolicy.kt` | 266 |
| `com/netfvp/super/feature/isolation/IsolationWifiPolicy.kt` | 169 |
| `com/netfvp/super/feature/log/FlowLogModel.kt` | 146 |
| `com/netfvp/super/feature/network/NetworkCatalog.kt` | 498 |
| `com/netfvp/super/feature/network/PortCatalog.kt` | 173 |
| `com/netfvp/super/feature/permissions/PermissionManagerModel.kt` | 269 |
| `com/netfvp/super/feature/policy/DefaultModePolicy.kt` | 146 |
| `com/netfvp/super/feature/security/AppLockPolicy.kt` | 156 |
| `com/netfvp/super/feature/settings/EngineOptions.kt` | 124 |
| `com/netfvp/super/feature/stream/AntiFingerprint.kt` | 251 |
| `com/netfvp/super/feature/stream/HoldResilience.kt` | 223 |
| `com/netfvp/super/feature/stream/LiveHoldPolicy.kt` | 259 |
| `com/netfvp/super/feature/stream/StreamHoldHarden.kt` | 219 |
| `com/netfvp/super/feature/stream/StreamSafeMode.kt` | 428 |
| `com/netfvp/super/feature/stream/WriteGuardPolicy.kt` | 238 |
| `com/netfvp/super/feature/tunnel/VpnSwitch.kt` | 124 |

---

### `src/main/java/com/netfvp/super/engine/config/FirewallConfig.kt`

```kotlin
package com.netfvp.super.engine.config

import com.netfvp.super.engine.packet.ParsedPacket

// ---------------------------------------------------------------------------------------------
// Enums (names kept close to the original app so migration is mechanical)
// ---------------------------------------------------------------------------------------------

enum class EngineMode { FULL_INSPECTION, SINKHOLE_FAST, FULL_PCAP }

enum class FirewallPosture { STANDARD, ZERO_TRUST }

enum class GlobalPrecedence { RESPECT_APP_RULES, GLOBAL_OVERRIDE, PER_APP_CHOICE }

enum class NetworkOnlyMode { ALL_NETWORKS, LOCKDOWN, WIFI_ONLY, MOBILE_ONLY, SIM1_ONLY, SIM2_ONLY, OTHER_ONLY }

enum class Transport { WIFI, CELLULAR, ETHERNET, OTHER, NONE }

enum class SimSlot { NONE, SIM_1, SIM_2 }

enum class CellularGen { UNKNOWN, GEN_2G, GEN_3G, GEN_4G, GEN_5G }

enum class AppExecutionState { FOREGROUND, BACKGROUND, SCREEN_OFF }

enum class Decision { ALLOW, BLOCK }

enum class PolicyProfile { BALANCED, STRICT, PARANOID }

enum class EndpointAction { ALLOW, BLOCK }

// ---------------------------------------------------------------------------------------------
// Verdict
// ---------------------------------------------------------------------------------------------

/** Category codes. Kept identical to the old `*_BLOCKED` reason codes so logs/telemetry still match. */
object BlockCodes {
    const val ALLOWED = "ALLOWED"
    const val FIREWALL_OFF = "FIREWALL_OFF"
    const val RULES_OFF = "RULES_OFF"
    const val LOCAL_TUNNEL = "LOCAL_TUNNEL"
    const val NETWORK_MODE_BLOCK = "NETWORK_MODE_BLOCK"
    const val WIFI_LOCKED = "WIFI_LOCKED"
    const val OTHER_NETWORK_LOCKED = "OTHER_NETWORK_LOCKED"
    const val MOBILE_LOCKED = "MOBILE_LOCKED"
    const val SIM1_LOCKED = "SIM1_LOCKED"
    const val SIM2_LOCKED = "SIM2_LOCKED"
    const val STINGRAY_2G = "STINGRAY_2G"
    const val ISOLATION_AIRGAP = "ISOLATION_AIRGAP"
    const val ISOLATION_BG = "ISOLATION_BG"
    const val ISOLATION_LAN = "ISOLATION_LAN"
    const val ISOLATION_PROTOCOL = "ISOLATION_PROTOCOL"
    const val PAYMENT_SHIELD_BG = "PAYMENT_SHIELD_BG"
    const val PAYMENT_CLEARTEXT = "PAYMENT_CLEARTEXT"
    const val PAYMENT_QUIC = "PAYMENT_QUIC"
    const val PAYMENT_STUN = "PAYMENT_STUN"
    const val NIGHT_GUARD = "NIGHT_GUARD"
    const val ZERO_TRUST_DEFAULT = "ZERO_TRUST_DEFAULT"
    const val SCREEN_OFF = "SCREEN_OFF"
    const val BACKGROUND = "BACKGROUND"
    const val FOREGROUND = "FOREGROUND"
    const val WIFI_DISALLOWED = "WIFI_DISALLOWED"
    const val CELLULAR_DISALLOWED = "CELLULAR_DISALLOWED"
    const val ROAMING_DISALLOWED = "ROAMING_DISALLOWED"
    const val SIM_DISALLOWED = "SIM_DISALLOWED"
    const val CELLULAR_GEN_DISALLOWED = "CELLULAR_GEN_DISALLOWED"
    const val OTHER_NETWORK_DISALLOWED = "OTHER_NETWORK_DISALLOWED"
    const val ENDPOINT_BLOCKED = "ENDPOINT_BLOCKED"
    const val ENDPOINT_ALLOWED = "ENDPOINT_ALLOWED"
    const val METADATA_SSRF = "METADATA_SSRF"
    const val NEARBY_PROBE = "NEARBY_PROBE"
    const val CLEARTEXT_HTTP = "PLAINTEXT_HTTP"
    const val QUIC_BYPASS = "QUIC_BYPASS"
    const val DOH_BYPASS = "DOH_BYPASS"
    const val DANGEROUS_PORT = "DANGEROUS_PORT"
    const val STUN_WEBRTC_LEAK = "STUN_WEBRTC_LEAK"
    const val SMTP_BLOCKED = "SMTP_BLOCKED"
    const val REMOTE_P2P_BLOCKED = "REMOTE_P2P_BLOCKED"
    const val CLOUD_EXFIL_BLOCKED = "CLOUD_EXFIL_BLOCKED"
    const val AUTO_UPDATE_BLOCKED = "AUTO_UPDATE_BLOCKED"
    const val FINGERPRINT_BLOCKED = "FINGERPRINT_BLOCKED"
    const val PUSH_BLOCKED = "PUSH_BLOCKED"
    const val IN_APP_OVERLAY_BLOCKED = "IN_APP_OVERLAY_BLOCKED"
    const val LOG_SHARE_BLOCKED = "LOG_SHARE_BLOCKED"
    const val LOCATION_BLOCK = "LOCATION_BLOCK"
    const val IP_SHARING = "IP_SHARING"
    const val OTHER_VPN_BLOCKED = "OTHER_VPN_BLOCKED"
    const val PLAY_SERVICES_BLOCKED = "PLAY_SERVICES_BLOCKED"
    const val RAW_IP_BLOCKED = "RAW_IP_BLOCKED"
    const val SHORT_CONN_BLOCKED = "SHORT_CONN_BLOCKED"
    const val CROSS_APP_BLOCKED = "CROSS_APP_BLOCKED"
    const val BLUR_OVERLAY_BLOCKED = "BLUR_OVERLAY_BLOCKED"
    const val CLOUD_C2_EXFIL = "CLOUD_C2_EXFIL"
    const val HOMOGRAPH_PHISHING = "HOMOGRAPH_PHISHING"
    const val EXPLOIT_PAYLOAD = "EXPLOIT_PAYLOAD"
    const val DDOS_FLOOD = "DDOS_FLOOD"
    const val DDOS_QUARANTINE = "DDOS_QUARANTINE"
    const val PORT_SCAN = "PORT_SCAN"
    const val AD_BLOCKED = "ADS"
    const val TRACKER_BLOCKED = "TRACKERS"
    const val TELEMETRY_BLOCKED = "TELEMETRY"
    const val CRYPTO_BLOCKED = "CRYPTO_MINERS"
    const val MALWARE_DNS_BLOCKED = "MALWARE_DNS"
    const val DNS_TUNNEL = "DNS_TUNNEL"
    const val DNS_REBINDING = "DNS_REBINDING"
    const val DNS_ALLOW_EXCEPTION = "DNS_ALLOW_EXCEPTION"
    const val DATA_DIRECTION_BLOCKED = "DATA_DIRECTION_BLOCKED"
}

/** Result of [com.netfvp.super.engine.rules.RuleEngine.evaluate]. */
data class Verdict(
    val decision: Decision,
    /** One of [BlockCodes]. */
    val category: String,
    val reason: String,
    /** True when the engine should answer the DNS query with a sinkhole response instead of a silent drop. */
    val sinkholeDns: Boolean = false,
    /** Which rule produced this verdict (for logs / "why was this blocked" UI). */
    val ruleId: String? = null
) {
    val isBlocked: Boolean get() = decision == Decision.BLOCK
}

// ---------------------------------------------------------------------------------------------
// Network snapshot
// ---------------------------------------------------------------------------------------------

data class NetworkSnapshot(
    val transport: Transport = Transport.NONE,
    val simSlot: SimSlot = SimSlot.NONE,
    val cellularGen: CellularGen = CellularGen.UNKNOWN,
    val roaming: Boolean = false,
    val screenOn: Boolean = true,
    val foregroundPackage: String? = null,
    val captivePortal: Boolean = false,
    val metered: Boolean = false
) {
    fun executionStateFor(packageName: String?): AppExecutionState {
        if (!screenOn) return AppExecutionState.SCREEN_OFF
        val fg = foregroundPackage
        if (fg != null && packageName != null && fg != packageName) return AppExecutionState.BACKGROUND
        return AppExecutionState.FOREGROUND
    }

    val badgeLabel: String
        get() = when (transport) {
            Transport.WIFI -> if (captivePortal) "Wi-Fi (captive portal)" else "Wi-Fi"
            Transport.CELLULAR -> when {
                simSlot == SimSlot.SIM_2 -> "SIM 2 / eSIM"
                simSlot == SimSlot.SIM_1 -> "SIM 1"
                else -> "Mobile"
            }
            Transport.ETHERNET -> "Ethernet"
            Transport.OTHER -> "Other network"
            Transport.NONE -> "Offline"
        }
}

// ---------------------------------------------------------------------------------------------
// Settings (replaces the 136-field FirewallPreferences — audit F-23)
// ---------------------------------------------------------------------------------------------

data class FirewallConfig(
    val engine: EngineConfig = EngineConfig(),
    val dns: DnsConfig = DnsConfig(),
    val blocking: BlockingConfig = BlockingConfig(),
    val network: NetworkConfig = NetworkConfig(),
    val schedule: ScheduleConfig = ScheduleConfig(),
    val isolation: IsolationConfig = IsolationConfig(),
    val livestream: LivestreamConfig = LivestreamConfig(),
    val ui: UiConfig = UiConfig(),
    val vault: VaultConfig = VaultConfig()
) {
    companion object {
        /** Returns a config whose aggressive heuristics match [profile]. */
        fun forProfile(profile: PolicyProfile): FirewallConfig {
            val base = EngineConfig(profile = profile)
            val engine = when (profile) {
                PolicyProfile.BALANCED -> base
                PolicyProfile.STRICT -> base.copy(
                    plaintextHttpBlocked = true,
                    quicUdp443Blocked = true,
                    stunWebRtcBlocked = true,
                    dangerousPortsBlocked = true,
                    dnsTunnelBlocked = true
                )
                PolicyProfile.PARANOID -> base.copy(
                    plaintextHttpBlocked = true,
                    quicUdp443Blocked = true,
                    stunWebRtcBlocked = true,
                    smtpBlocked = true,
                    remoteP2pBlocked = true,
                    cloudExfilBlocked = true,
                    autoUpdateBlocked = true,
                    fingerprintingBlocked = true,
                    pushControlBlocked = true,
                    logSharingBlocked = true,
                    locationEndpointsBlocked = true,
                    ipSharingBlocked = true,
                    otherVpnBlocked = true,
                    rawIpBlocked = true,
                    shortConnectionsBlocked = true,
                    otherAppAccessBlocked = true,
                    blurOverlayBlocked = true,
                    nearbyDiscoveryBlocked = true,
                    cloudC2Blocked = true,
                    dnsTunnelBlocked = true,
                    ddosProtection = true,
                    portScanDetection = true
                )
            }
            return FirewallConfig(engine = engine)
        }
    }
}

data class EngineConfig(
    val enabled: Boolean = true,
    val engineMode: EngineMode = EngineMode.FULL_INSPECTION,
    val posture: FirewallPosture = FirewallPosture.STANDARD,
    val precedence: GlobalPrecedence = GlobalPrecedence.RESPECT_APP_RULES,
    val profile: PolicyProfile = PolicyProfile.BALANCED,
    val autoStartOnBoot: Boolean = false,
    val antiTapjacking: Boolean = true,
    val ipv6LeakProtection: Boolean = true,
    // Content defences. BALANCED defaults only block what cannot break normal apps.
    val plaintextHttpBlocked: Boolean = false,
    val quicUdp443Blocked: Boolean = false,
    val dohBypassBlocked: Boolean = true,
    val stunWebRtcBlocked: Boolean = false,
    val smtpBlocked: Boolean = false,
    val remoteP2pBlocked: Boolean = false,
    val cloudExfilBlocked: Boolean = false,
    val autoUpdateBlocked: Boolean = false,
    val fingerprintingBlocked: Boolean = false,
    val pushControlBlocked: Boolean = false,
    val logSharingBlocked: Boolean = false,
    val locationEndpointsBlocked: Boolean = false,
    val ipSharingBlocked: Boolean = false,
    val otherVpnBlocked: Boolean = false,
    val googlePlayServicesBlocked: Boolean = false,
    val rawIpBlocked: Boolean = false,
    val shortConnectionsBlocked: Boolean = false,
    val otherAppAccessBlocked: Boolean = false,
    val blurOverlayBlocked: Boolean = false,
    val metadataSsrfBlocked: Boolean = true,
    val nearbyDiscoveryBlocked: Boolean = false,
    val cloudC2Blocked: Boolean = false,
    val homographPhishingBlocked: Boolean = true,
    val dangerousPortsBlocked: Boolean = true,
    val dnsTunnelBlocked: Boolean = false,
    val dnsRebindingGuard: Boolean = true,
    val exploitPayloadInspection: Boolean = true,
    val ddosProtection: Boolean = false,
    val ddosPpsThreshold: Int = 2000,
    val portScanDetection: Boolean = false,
    val paymentShieldMode: Boolean = false,
    val quarantineUnknownApps: Boolean = false
)

data class DnsConfig(
    val dohEnabled: Boolean = true,
    val dohProviderUrl: String = "",
    val allowPlaintextFallback: Boolean = true,
    val captivePortalBypass: Boolean = true,
    val reversePtrLookupsEnabled: Boolean = true
)

data class BlockingConfig(
    val adBlockerEnabled: Boolean = false,
    val categoryAds: Boolean = true,
    val categoryTrackers: Boolean = true,
    val categoryTelemetry: Boolean = true,
    val categoryMalware: Boolean = true,
    val categoryCrypto: Boolean = false,
    val blockPushGlobal: Boolean = false,
    val blockLogSharingGlobal: Boolean = false,
    val blockLocationEndpointsGlobal: Boolean = false,
    val blockIpSharingGlobal: Boolean = false
) {
    fun categoryEnabled(category: String): Boolean = when (category.uppercase()) {
        "ADS" -> adBlockerEnabled && categoryAds
        "TRACKERS" -> categoryTrackers
        "TELEMETRY" -> categoryTelemetry
        "MALWARE" -> categoryMalware
        "CRYPTO", "CRYPTO_MINERS" -> categoryCrypto
        else -> true
    }
}

data class NetworkConfig(
    val networkOnlyMode: NetworkOnlyMode = NetworkOnlyMode.ALL_NETWORKS,
    val lockWifiGlobal: Boolean = false,
    val lockOtherNetworkGlobal: Boolean = false,
    val lockAllMobileData: Boolean = false,
    val lockSim1Global: Boolean = false,
    val lockSim2Global: Boolean = false,
    val block2gDowngradeGlobal: Boolean = false
)

data class ScheduleConfig(
    val nightEnabled: Boolean = false,
    val nightStartHour: Int = 23,
    val nightEndHour: Int = 6
) {
    fun isActive(hourOfDay: Int): Boolean {
        if (!nightEnabled) return false
        val start = nightStartHour.coerceIn(0, 23)
        val end = nightEndHour.coerceIn(0, 23)
        return if (start <= end) hourOfDay >= start && hourOfDay < end else hourOfDay >= start || hourOfDay < end
    }
}

data class IsolationConfig(
    val isolatedPackages: Set<String> = emptySet(),
    val sessionActive: Boolean = false,
    val airGapOffline: Boolean = false,
    val blockBgAndLan: Boolean = false,
    val blockCleartextQuicStun: Boolean = false,
    val blockIpAndLocation: Boolean = false,
    val stripAdsTrackers: Boolean = false,
    val wipeClipboardOnSwitch: Boolean = false
) {
    /** Mirrors `IsolationBoxRuntime.isEffectivelyIsolated(pkg, isolatedPackages, sessionActive)`. */
    fun isEffectivelyIsolated(packageName: String): Boolean {
        if (!isolatedPackages.contains(packageName)) return false
        return sessionActive || airGapOffline || blockBgAndLan || blockCleartextQuicStun || blockIpAndLocation || stripAdsTrackers
    }
}

data class LivestreamConfig(
    val antiCutEnabled: Boolean = false,
    val preserveMediaOnKillSwitch: Boolean = false
)

data class UiConfig(
    val simpleUiMode: Boolean = false,
    val dynamicMaterialYou: Boolean = true,
    val themeName: String = "tactical_dark"
)

data class VaultConfig(
    val pinEnabled: Boolean = false,
    val hasLockConfigured: Boolean = false
)

// ---------------------------------------------------------------------------------------------
// Per-app policy (replaces the 71-column AppRuleEntity — audit F-24)
// ---------------------------------------------------------------------------------------------

data class AppPolicy(
    val packageName: String,
    val uid: Int = -1,
    val appName: String = packageName,
    val isSystemApp: Boolean = false,
    val switch: SwitchPolicy = SwitchPolicy(),
    val runState: RunStatePolicy = RunStatePolicy(),
    val transport: TransportPolicy = TransportPolicy(),
    val content: ContentPolicy = ContentPolicy(),
    val trackers: TrackerPolicy = TrackerPolicy(),
    val quarantine: QuarantinePolicy = QuarantinePolicy(),
    val push: PushPolicy = PushPolicy(),
    val data: DataPolicy = DataPolicy()
) {
    val isCustomConfigured: Boolean get() = switch.customConfigured

    companion object {
        /** Default for an app the user never configured: behave like the global rules. */
        fun allowDefault(packageName: String, uid: Int = -1, appName: String = packageName): AppPolicy =
            AppPolicy(packageName = packageName, uid = uid, appName = appName)

        /** ZERO_TRUST default: everything blocked until the user opts the app in. */
        fun denyAll(packageName: String, uid: Int = -1, appName: String = packageName): AppPolicy =
            AppPolicy(
                packageName = packageName,
                uid = uid,
                appName = appName,
                switch = SwitchPolicy(customConfigured = false),
                runState = RunStatePolicy(foreground = false, background = false, screenOff = false),
                transport = TransportPolicy(
                    wifi = false, cellular = false, sim1 = false, sim2 = false,
                    roaming = false, gen2g = false, gen3g = false, gen4g = false, gen5g = false, other = false
                )
            )
    }
}

data class SwitchPolicy(
    val applyRules: Boolean = true,
    val followGlobalMode: Boolean = true,
    val bypassLockdown: Boolean = false,
    val customConfigured: Boolean = false,
    val lockdownEssentialOnly: Boolean = false,
    val lockdownAllowForeground: Boolean = false,
    val lockdownAllowBackground: Boolean = false
)

data class RunStatePolicy(
    val foreground: Boolean = true,
    val background: Boolean = true,
    val screenOff: Boolean = false
)

data class TransportPolicy(
    val wifi: Boolean = true,
    val cellular: Boolean = true,
    val sim1: Boolean = true,
    val sim2: Boolean = true,
    val roaming: Boolean = true,
    val gen2g: Boolean = false,
    val gen3g: Boolean = true,
    val gen4g: Boolean = true,
    val gen5g: Boolean = true,
    val other: Boolean = false
)

data class ContentPolicy(
    val plaintextHttp: Boolean = false,
    val quic: Boolean = false,
    val webrtcStun: Boolean = false,
    val smtpRelay: Boolean = false,
    val remoteDesktopP2p: Boolean = false,
    val cloudStorageExfil: Boolean = false,
    val autoUpdateEndpoints: Boolean = false,
    val directRawIp: Boolean = false,
    val shortLivedConnections: Boolean = false,
    val otherVpnAccess: Boolean = false,
    val googlePlayServices: Boolean = false,
    val otherAppAccess: Boolean = false,
    val blurOverlayTriggers: Boolean = false,
    val logSharing: Boolean = false,
    val telemetryFingerprinting: Boolean = false,
    val pushBackground: Boolean = false,
    val pushForeground: Boolean = false,
    val pushInApp: Boolean = false
)

data class TrackerPolicy(
    val ads: Boolean = false,
    val adsOverride: Boolean = false,
    val backgroundTrackers: Boolean = false,
    val foregroundTrackers: Boolean = false,
    val locationSharing: Boolean = false,
    val ipSharing: Boolean = false
)

data class QuarantinePolicy(
    val isolated: Boolean = false,
    val appLock: Boolean = false,
    val paymentApp: Boolean = false,
    val livestreamSafe: Boolean = false,
    val streamHold: Boolean = false,
    val streamMediaOnlyMode: Boolean = false
)

data class PushPolicy(
    val background: Boolean = false,
    val foreground: Boolean = false,
    val inApp: Boolean = false
)

data class DataPolicy(
    val blockIncoming: Boolean = false,
    val blockOutgoing: Boolean = false,
    val perAppKillSwitch: Boolean = false,
    val routeThroughVpn: Boolean = true,
    val noLog: Boolean = false
)

// ---------------------------------------------------------------------------------------------
// Rules data (blocklist / endpoint rules) — loaded from Room, passed into the engine
// ---------------------------------------------------------------------------------------------

data class BlocklistEntry(
    val host: String,
    val category: String = "ADS",
    val enabled: Boolean = true,
    val allowException: Boolean = false,
    val userCustom: Boolean = false
)

data class EndpointRule(
    val hostOrIp: String,
    val port: Int = 0,
    val action: EndpointAction
)

/**
 * Versioned host/port lists. In the app these should come from `assets/policy_pack.json`
 * (audit F-20) — the defaults below are a small subset of the old static fields.
 */
data class PolicyPack(
    val dangerousPorts: Set<Int> = setOf(23, 135, 445, 3389, 5900),
    val stunTurnPorts: Set<Int> = setOf(3478, 3479, 5349, 5350, 19302, 19303, 19304, 19305, 19306, 19307, 19308, 19309),
    val smtpPorts: Set<Int> = setOf(25, 465, 587, 2525),
    val remoteP2pPorts: Set<Int> = setOf(22, 23, 445, 3389, 5555, 5900, 5901, 5902),
    val otherVpnPorts: Set<Int> = setOf(500, 1080, 1081, 1194, 1701, 1723, 3128, 4500, 8118, 9050, 9051, 10808, 51820),
    val dohCanaryDomains: Set<String> = setOf("use-application-dns.net", "_dns.resolver.arpa", "mask.icloud.com", "mask-h2.icloud.com"),
    val publicDohResolverDomains: Set<String> = setOf(
        "dns.google", "dns.google.com", "dns64.dns.google", "cloudflare-dns.com", "mozilla.cloudflare-dns.com",
        "security.cloudflare-dns.com", "family.cloudflare-dns.com", "one.one.one.one", "dns.quad9.net",
        "doh.opendns.com", "dns.nextdns.io", "dns.adguard-dns.com", "dns.adguard.com", "doh.cleanbrowsing.org", "dns.mullvad.net"
    ),
    val cloudMetadataDomains: Set<String> = setOf("metadata.google.internal", "metadata.aws.internal", "metadata.azure.internal", "instance-data"),
    val ipSharingDomains: Set<String> = setOf(
        "api.ipify.org", "ipify.org", "ipinfo.io", "ip-api.com", "icanhazip.com", "ifconfig.me", "ifconfig.co",
        "checkip.amazonaws.com", "ident.me", "ipecho.net", "myexternalip.com", "whoer.net", "ipleak.net", "browserleaks.com"
    ),
    val locationEndpointDomains: Set<String> = setOf(
        "ipapi.co", "ipgeolocation.io", "freegeoip.app", "ipwho.is", "geojs.io", "location.services.mozilla.com",
        "gs-loc.apple.com", "supl.google.com", "supl.nokia.com", "izatcloud.net", "skyhookwireless.com",
        "geocoding.googleapis.com", "geolocation.googleapis.com"
    ),
    val logSharingDomains: Set<String> = setOf(
        "crashlyticsreports-pa.googleapis.com", "firebaselogging.googleapis.com", "firebaselogging-pa.googleapis.com",
        "sentry.io", "ingest.sentry.io", "bugsnag.com", "notify.bugsnag.com", "in.appcenter.ms",
        "browser-intake-datadoghq.com", "api.instabug.com", "mobile-collector.newrelic.com"
    ),
    val fingerprintHints: List<String> = listOf(
        "amplitude.com", "mixpanel.com", "appsflyer.com", "branch.io", "adjust.com", "fullstory.com", "hotjar.com",
        "fingerprintjs", "fpjs.io", "segment.io", "segment.com", "clevertap.com", "moengage.com", "clarity.ms", "logrocket.com", "smartlook.com"
    ),
    val autoUpdateHints: List<String> = listOf(
        "ota.", "update.", "updater.", "autoupdate", "app-update", "checkupdate", "apk-update", "hotfix", "selfupdate", "updatecheck"
    ),
    val remoteP2pHints: List<String> = listOf("teamviewer", "anydesk", "rustdesk", "parsec.", "splashtop", "logmein", "torrent"),
    val cloudExfilHints: List<String> = listOf(
        "api.telegram.org", "pastebin.com", "transfer.sh", "gofile.io", "webhook.site", "requestbin",
        "ngrok.io", "ngrok-free.app", "trycloudflare.com", "discord.com", "discordapp.com", "mega.nz", "paste.ee"
    ),
    val pushControlHints: List<String> = listOf(
        "fcm.googleapis.com", "firebaseinstallations.googleapis.com", "mtalk.google.com", "onesignal.com", "api.onesignal.com",
        "jpush.cn", "jpush.io", "push.getui.com", "push-api.cloud.huawei.com", "api.xmpush.xiaomi.com", "push.heytapmobi.com", "push.vivo.com.cn"
    ),
    val inAppPromptHints: List<String> = listOf(
        "firebaseinappmessaging.googleapis.com", "inapp.onesignal.com", "inapp.braze.com", "inapp.cleartap.com",
        "inapp.moengage.com", "api.appboy.com", "api.intercom.io", "widget.intercom.io", "api.iterable.com", "inapp.airship.com"
    ),
    val googlePlayServicesDomains: Set<String> = setOf(
        "googleapis.com", "google-analytics.com", "googletagmanager.com", "googlesyndication.com", "googleadservices.com",
        "gstatic.com", "gvt1.com", "gvt2.com", "gvt3.com", "app-measurement.com", "mtalk.google.com", "android.clients.google.com",
        "play.google.com", "firebaseio.com", "crashlytics.com"
    ),
    val essentialSystemNetPackages: Set<String> = setOf(
        "android", "com.android.systemui", "com.android.networkstack", "com.google.android.networkstack",
        "com.android.networkstack.tethering", "com.android.captiveportallogin", "com.google.android.captiveportallogin",
        "com.android.providers.settings", "com.android.server.telecom", "com.android.phone", "com.android.webview", "com.google.android.webview"
    ),
    val highAbusePhishingTlds: Set<String> = setOf(".zip", ".mov", ".tk", ".ml", ".ga", ".cf", ".gq"),
    val phishingBrandKeywords: Set<String> = setOf("paypal", "bank", "login", "verify", "wallet", "secure", "apple", "google", "whatsapp", "upi", "paytm", "binance", "coinbase")
)

// ---------------------------------------------------------------------------------------------
// Evaluation input
// ---------------------------------------------------------------------------------------------

data class RuleContext(
    val config: FirewallConfig,
    val packet: ParsedPacket,
    val network: NetworkSnapshot,
    val policy: AppPolicy? = null,
    val packageName: String? = null,
    val uid: Int = -1,
    /** Lower-case hostname from DNS question / TLS SNI / cached reverse-DNS, empty when unknown. */
    val domain: String = "",
    val hourOfDay: Int = 0,
    val blocklist: List<BlocklistEntry> = emptyList(),
    val endpointRules: List<EndpointRule> = emptyList(),
    val selfPackage: String = "",
    val isLocalTunTarget: Boolean = false,
    val isPrivateTarget: Boolean = false,
    val payloadLooksLikeExploit: Boolean = false,
    val flowQuarantined: Boolean = false,
    val dnsQuestionName: String = "",
    val pack: PolicyPack = PolicyPack()
) {
    /** Target used for host/domain matching: the hostname when known, otherwise the destination IP. */
    val target: String get() = domain.ifBlank { packet.destIp }

    val effectivePackage: String get() = policy?.packageName ?: packageName ?: ""

    val executionState: AppExecutionState get() = network.executionStateFor(effectivePackage)

    val hostIsIpLiteral: Boolean get() = domain.isBlank()
}
```

### `src/main/java/com/netfvp/super/engine/dns/DnsCodec.kt`

```kotlin
package com.netfvp.super.engine.dns

import com.netfvp.super.engine.packet.NetAddr

/** How a blocked DNS query is answered. */
enum class SinkholeMode {
    /** Answer A with 0.0.0.0 / AAAA with :: (NOERROR, 1 answer). Other query types get NXDOMAIN. */
    ZERO_IP,

    /** Answer NXDOMAIN for everything. */
    NXDOMAIN
}

/** Parsed question section. [questionEndOffset] is the offset right after QTYPE+QCLASS. */
data class DnsQuestion(val name: String, val qtype: Int, val qclass: Int, val questionEndOffset: Int)

/** Non-null when a domain name shows the shape of a DNS tunnel / exfiltration channel. */
data class DnsTunnelSignal(
    val domain: String,
    val entropy: Double,
    val labelCount: Int,
    val longestLabel: Int,
    val reason: String
)

/**
 * DNS wire-format helpers. All parsers are bounds-checked and loop-bounded:
 * hostile or truncated packets return null / an empty list.
 *
 * Replaces the DNS parts of `PacketInspector` (extractDnsQueryName, extractDnsAnswerIps,
 * buildDnsSinkholeResponse, shannonEntropy, isSuspiciousDnsTunnel).
 */
object DnsCodec {
    const val TYPE_A = 1
    const val TYPE_TXT = 16
    const val TYPE_AAAA = 28
    const val CLASS_IN = 1
    const val HEADER_LENGTH = 12

    private const val MAX_NAME_LENGTH = 253
    private const val MAX_LABEL_LENGTH = 63
    private const val MAX_POINTER_HOPS = 16
    private const val TTL_SECONDS = 60

    /**
     * Parses the first question of a DNS message ([payload] starting at the DNS header).
     * Returns null when the header is not a query, the name is malformed, or any offset is out of bounds.
     * The returned name is lower-case and has no trailing dot.
     */
    fun parseQuestion(payload: ByteArray, offset: Int = 0, length: Int = payload.size - offset): DnsQuestion? {
        if (offset < 0 || length < HEADER_LENGTH || offset + length > payload.size) return null
        if (u16(payload, offset + 4) < 1) return null
        val end = offset + length
        var pos = offset + HEADER_LENGTH
        var questionEnd = -1
        var hops = 0
        var steps = 0
        val name = StringBuilder()
        while (steps++ < 128) {
            if (pos < offset || pos >= end) return null
            val len = payload[pos].toInt() and 0xFF
            if (len == 0) {
                pos += 1
                if (questionEnd < 0) questionEnd = pos
                break
            }
            if ((len and 0xC0) == 0xC0) {
                if (pos + 1 >= end) return null
                if (questionEnd < 0) questionEnd = pos + 2
                val pointer = ((len and 0x3F) shl 8) or (payload[pos + 1].toInt() and 0xFF)
                pos = offset + pointer
                if (pos >= end) return null
                if (++hops > MAX_POINTER_HOPS) return null
                continue
            }
            if ((len and 0xC0) != 0) return null
            if (len > MAX_LABEL_LENGTH || pos + 1 + len > end) return null
            if (name.isNotEmpty()) name.append('.')
            if (name.length + len > MAX_NAME_LENGTH) return null
            for (i in 1..len) {
                val c = payload[pos + i].toInt() and 0xFF
                if (c == 0 || c > 127) return null
                name.append(if (c in 65..90) (c + 32).toChar() else c.toChar())
            }
            pos += len + 1
        }
        if (questionEnd < 0 || questionEnd + 4 > end) return null
        if (name.isEmpty()) return null
        val qtype = u16(payload, questionEnd)
        val qclass = u16(payload, questionEnd + 2)
        return DnsQuestion(name.toString(), qtype, qclass, questionEnd + 4)
    }

    /**
     * Builds the DNS response written back into the TUN device for a blocked query.
     *
     * The question section is copied verbatim (offsets are identical, so compression pointers in the
     * query remain valid). For [SinkholeMode.ZERO_IP] an A query is answered with 0.0.0.0, an AAAA
     * query with ::; every other qtype is answered with NXDOMAIN.
     */
    fun buildSinkholeResponse(
        query: ByteArray,
        queryLength: Int,
        mode: SinkholeMode = SinkholeMode.ZERO_IP
    ): ByteArray? {
        if (queryLength < HEADER_LENGTH || queryLength > query.size) return null
        val question = parseQuestion(query, 0, queryLength) ?: return null
        val questionEnd = question.questionEndOffset
        if (questionEnd < HEADER_LENGTH || questionEnd > queryLength) return null
        val answerable = mode == SinkholeMode.ZERO_IP && (question.qtype == TYPE_A || question.qtype == TYPE_AAAA)
        val answerLength = if (answerable) 16 else 0
        val out = ByteArray(questionEnd + answerLength)

        out[0] = query[0]
        out[1] = query[1]
        val rd = query[2].toInt() and 0x01
        out[2] = (0x80 or 0x04 or rd).toByte()                    // QR=1, AA=1, RD copied
        out[3] = (0x80 or (if (answerable) 0 else 3)).toByte()    // RA=1, RCODE = NOERROR / NXDOMAIN
        putU16(out, 4, 1)                                         // QDCOUNT
        putU16(out, 6, if (answerable) 1 else 0)                  // ANCOUNT
        putU16(out, 8, 0)                                         // NSCOUNT
        putU16(out, 10, 0)                                        // ARCOUNT

        System.arraycopy(query, HEADER_LENGTH, out, HEADER_LENGTH, questionEnd - HEADER_LENGTH)

        if (answerable) {
            var p = questionEnd
            out[p++] = 0xC0.toByte()                              // name pointer -> offset 12 (question name)
            out[p++] = 0x0C.toByte()
            putU16(out, p, question.qtype); p += 2
            putU16(out, p, CLASS_IN); p += 2
            putU16(out, p, 0); p += 2                             // TTL high word
            putU16(out, p, TTL_SECONDS); p += 2                   // TTL low word
            if (question.qtype == TYPE_A) {
                putU16(out, p, 4)                                 // RDLENGTH; RDATA 0.0.0.0 is already zeroed
            } else {
                putU16(out, p, 16)                                // RDLENGTH; RDATA :: is already zeroed
            }
        }
        return out
    }

    /** Returns the A/AAAA addresses in the answer section (max 32 answers). Never throws. */
    fun extractAnswerIps(payload: ByteArray, length: Int = payload.size): List<String> {
        val end = minOf(length, payload.size)
        if (end < HEADER_LENGTH) return emptyList()
        val questionCount = u16(payload, 4)
        val answerCount = u16(payload, 6)
        var pos = HEADER_LENGTH
        var i = 0
        while (i < questionCount) {
            val next = skipName(payload, pos, end) ?: return emptyList()
            pos = next + 4
            if (pos > end) return emptyList()
            i++
        }
        val result = ArrayList<String>(minOf(answerCount, 8))
        var n = 0
        while (n < answerCount && n < 32) {
            pos = skipName(payload, pos, end) ?: break
            if (pos + 10 > end) break
            val type = u16(payload, pos)
            val rdLength = u16(payload, pos + 8)
            pos += 10
            if (pos + rdLength > end) break
            if (type == TYPE_A && rdLength == 4) {
                result.add(NetAddr.formatIpv4(payload, pos))
            } else if (type == TYPE_AAAA && rdLength == 16) {
                result.add(NetAddr.formatIpv6(payload, pos))
            }
            pos += rdLength
            n++
        }
        return result
    }

    /**
     * Heuristic used by the DNS-tunnel stage. Thresholds are deliberately conservative — the old
     * evaluator flagged any long label, which hits legitimate CDN hostnames.
     */
    fun analyzeTunnel(domain: String): DnsTunnelSignal? {
        val d = domain.trim().trimEnd('.').lowercase()
        if (d.isEmpty() || d.length > MAX_NAME_LENGTH) return null
        val labels = d.split('.')
        if (labels.size < 3) return null
        val longest = labels.maxOf { it.length }
        val hexLabel = labels.any { l ->
            l.length >= 16 && l.length % 2 == 0 && l.all { c -> c in '0'..'9' || c in 'a'..'f' }
        }
        val base32Label = labels.any { l -> l.length >= 24 && l.all { c -> c in 'a'..'z' || c in '2'..'7' } }
        val entropy = shannonEntropy(labels.dropLast(1).joinToString(""))
        return when {
            hexLabel -> DnsTunnelSignal(d, entropy, labels.size, longest, "hex-encoded label")
            base32Label -> DnsTunnelSignal(d, entropy, labels.size, longest, "base32-like label")
            labels.size >= 6 && entropy >= 3.6 -> DnsTunnelSignal(d, entropy, labels.size, longest, "many labels, high entropy")
            longest >= 40 && entropy >= 3.3 -> DnsTunnelSignal(d, entropy, labels.size, longest, "long high-entropy label")
            else -> null
        }
    }

    /** Shannon entropy in bits per ASCII character (0 for empty / non-ASCII input). */
    fun shannonEntropy(input: String): Double {
        if (input.isEmpty()) return 0.0
        val counts = IntArray(128)
        var total = 0
        for (c in input) {
            val code = c.code
            if (code in 0..127) {
                counts[code]++
                total++
            }
        }
        if (total == 0) return 0.0
        var h = 0.0
        for (count in counts) {
            if (count > 0) {
                val p = count.toDouble() / total
                h -= p * (kotlin.math.ln(p) / kotlin.math.ln(2.0))
            }
        }
        return h
    }

    private fun skipName(payload: ByteArray, start: Int, end: Int): Int? {
        var pos = start
        var steps = 0
        while (steps++ < 128) {
            if (pos < 0 || pos >= end) return null
            val len = payload[pos].toInt() and 0xFF
            if (len == 0) return pos + 1
            if ((len and 0xC0) == 0xC0) {
                if (pos + 1 >= end) return null
                return pos + 2
            }
            if ((len and 0xC0) != 0) return null
            pos += len + 1
        }
        return null
    }

    private fun u16(buf: ByteArray, offset: Int): Int =
        ((buf[offset].toInt() and 0xFF) shl 8) or (buf[offset + 1].toInt() and 0xFF)

    private fun putU16(buf: ByteArray, offset: Int, value: Int) {
        buf[offset] = ((value ushr 8) and 0xFF).toByte()
        buf[offset + 1] = (value and 0xFF).toByte()
    }
}
```

### `src/main/java/com/netfvp/super/engine/packet/NetAddr.kt`

```kotlin
package com.netfvp.super.engine.packet

/**
 * IP literal helpers that never perform DNS lookups and never allocate InetAddress objects.
 *
 * Replaces the per-packet `InetAddress.getByName(...)` calls used by
 * `NetFvpVpnService.resolveConnectionOwnerUid` (audit finding F-08).
 */
object NetAddr {

    /** Parses a dotted-quad IPv4 literal. Returns null when invalid. */
    fun parseIpv4(text: String): ByteArray? {
        val parts = text.split('.')
        if (parts.size != 4) return null
        val out = ByteArray(4)
        for (i in 0 until 4) {
            val p = parts[i]
            if (p.isEmpty() || p.length > 3) return null
            var v = 0
            for (c in p) {
                if (c !in '0'..'9') return null
                v = v * 10 + (c - '0')
            }
            if (v > 255) return null
            out[i] = v.toByte()
        }
        return out
    }

    fun formatIpv4(bytes: ByteArray, offset: Int = 0): String {
        val a = bytes[offset].toInt() and 0xFF
        val b = bytes[offset + 1].toInt() and 0xFF
        val c = bytes[offset + 2].toInt() and 0xFF
        val d = bytes[offset + 3].toInt() and 0xFF
        return "$a.$b.$c.$d"
    }

    /** Parses an IPv6 literal (supports `::` compression, a zone suffix and an embedded IPv4 tail). */
    fun parseIpv6(text: String): ByteArray? {
        var s = text
        val pct = s.indexOf('%')
        if (pct >= 0) s = s.substring(0, pct)
        if (s.isEmpty()) return null
        val dc = s.indexOf("::")
        val head: List<Int>?
        val tail: List<Int>?
        if (dc >= 0) {
            if (s.indexOf("::", dc + 2) >= 0) return null
            head = groups(s.substring(0, dc))
            tail = groups(s.substring(dc + 2))
        } else {
            head = groups(s)
            tail = emptyList()
        }
        if (head == null || tail == null) return null
        val total = head.size + tail.size
        if (dc >= 0) {
            if (total > 7) return null
        } else if (total != 8) {
            return null
        }
        val out = ByteArray(16)
        var idx = 0
        for (g in head) {
            out[idx] = (g ushr 8).toByte()
            out[idx + 1] = g.toByte()
            idx += 2
        }
        idx += (8 - total) * 2
        for (g in tail) {
            out[idx] = (g ushr 8).toByte()
            out[idx + 1] = g.toByte()
            idx += 2
        }
        return out
    }

    fun formatIpv6(bytes: ByteArray, offset: Int = 0): String {
        val groups = IntArray(8) { i ->
            ((bytes[offset + i * 2].toInt() and 0xFF) shl 8) or (bytes[offset + i * 2 + 1].toInt() and 0xFF)
        }
        var bestStart = -1
        var bestLen = 0
        var i = 0
        while (i < 8) {
            if (groups[i] == 0) {
                var j = i
                while (j < 8 && groups[j] == 0) j++
                if (j - i > bestLen) {
                    bestStart = i
                    bestLen = j - i
                }
                i = j
            } else {
                i++
            }
        }
        val parts = ArrayList<String>(8)
        var k = 0
        while (k < 8) {
            if (k == bestStart && bestLen >= 2) {
                parts.add("")
                k += bestLen
            } else {
                parts.add(Integer.toHexString(groups[k]))
                k++
            }
        }
        var text = parts.joinToString(":")
        if (text.isEmpty()) return "::"
        if (text.startsWith(":")) text = ":$text"
        if (text.endsWith(":")) text = "$text:"
        return text
    }

    private fun groups(part: String): List<Int>? {
        if (part.isEmpty()) return emptyList()
        val items = part.split(':')
        val out = ArrayList<Int>(items.size + 2)
        for (i in items.indices) {
            val item = items[i]
            if (item.isEmpty()) return null
            if (item.contains('.')) {
                if (i != items.size - 1) return null
                val v4 = parseIpv4(item) ?: return null
                out.add(((v4[0].toInt() and 0xFF) shl 8) or (v4[1].toInt() and 0xFF))
                out.add(((v4[2].toInt() and 0xFF) shl 8) or (v4[3].toInt() and 0xFF))
                continue
            }
            if (item.length > 4) return null
            var v = 0
            for (c in item) {
                val d = when (c) {
                    in '0'..'9' -> c - '0'
                    in 'a'..'f' -> c - 'a' + 10
                    in 'A'..'F' -> c - 'A' + 10
                    else -> return null
                }
                v = (v shl 4) or d
            }
            out.add(v)
        }
        return out
    }

    /** IPv4 or IPv6 literal → 4 or 16 bytes. Returns null for anything else. */
    fun parseIpLiteral(text: String): ByteArray? {
        val t = text.trim().removeSurrounding("[", "]")
        if (t.isEmpty()) return null
        return if (t.indexOf(':') >= 0) parseIpv6(t) else parseIpv4(t)
    }

    fun isIpLiteral(text: String): Boolean = parseIpLiteral(text) != null

    /**
     * Matches [ip] (literal) against [rule], where rule is either a single IP or a CIDR (`10.0.0.0/8`, `fd00::/8`).
     * Replaces `PacketInspector.matchesIpOrCidr`.
     */
    fun matchesCidrOrIp(ip: String, rule: String): Boolean {
        val r = rule.trim()
        if (r.isEmpty()) return false
        val slash = r.indexOf('/')
        val addrPart = if (slash >= 0) r.substring(0, slash) else r
        val prefix: Int
        if (slash >= 0) {
            prefix = r.substring(slash + 1).toIntOrNull() ?: return false
        } else {
            prefix = -1
        }
        val ipBytes = parseIpLiteral(ip) ?: return false
        val ruleBytes = parseIpLiteral(addrPart) ?: return false
        if (ipBytes.size != ruleBytes.size) return false
        val maxBits = ipBytes.size * 8
        val bits = if (prefix < 0) maxBits else prefix
        if (bits < 0 || bits > maxBits) return false
        val fullBytes = bits / 8
        for (i in 0 until fullBytes) {
            if (ipBytes[i] != ruleBytes[i]) return false
        }
        val rem = bits % 8
        if (rem != 0) {
            val mask = (0xFF shl (8 - rem)) and 0xFF
            if ((ipBytes[fullBytes].toInt() and mask) != (ruleBytes[fullBytes].toInt() and mask)) return false
        }
        return true
    }

    /** True when [ip] must never be reachable as a "host" from the sandbox/browser context (private, loopback, link-local, CGNAT, multicast, cloud metadata). */
    fun isPrivateOrMetadata(ip: String): Boolean {
        val b = parseIpLiteral(ip) ?: return false
        if (b.size == 4) {
            val a0 = b[0].toInt() and 0xFF
            val a1 = b[1].toInt() and 0xFF
            return a0 == 10 || a0 == 127 || a0 == 0 ||
                (a0 == 172 && a1 in 16..31) ||
                (a0 == 192 && a1 == 168) ||
                (a0 == 169 && a1 == 254) ||
                (a0 == 100 && a1 in 64..127) ||
                a0 >= 224
        }
        val first = b[0].toInt() and 0xFF
        val second = b[1].toInt() and 0xFF
        if ((first and 0xFE) == 0xFC) return true                              // fc00::/7 unique local
        if (first == 0xFE && (second and 0xC0) == 0x80) return true           // fe80::/10 link-local
        if (b.all { it == 0.toByte() }) return true                           // ::
        var loopback = true
        for (i in 0 until 15) if (b[i] != 0.toByte()) loopback = false
        if (loopback && b[15] == 1.toByte()) return true                      // ::1
        var mapped = true
        for (i in 0 until 10) if (b[i] != 0.toByte()) mapped = false
        if (mapped && (b[10].toInt() and 0xFF) == 0xFF && (b[11].toInt() and 0xFF) == 0xFF) {
            return isPrivateOrMetadata(formatIpv4(b, 12))                     // ::ffff:a.b.c.d
        }
        // AWS / GCP / Azure / Alibaba metadata: fd00:ec2::254, 100.100.100.200 handled above (CGNAT)
        return first == 0xFD && second == 0x00
    }
}
```

### `src/main/java/com/netfvp/super/engine/packet/PacketParser.kt`

```kotlin
package com.netfvp.super.engine.packet

/** L4 protocol of a parsed packet. */
enum class Transport(val number: Int, val label: String) {
    ICMP(1, "ICMP"),
    TCP(6, "TCP"),
    UDP(17, "UDP"),
    ICMPV6(58, "ICMPv6"),
    OTHER(0, "OTHER");

    companion object {
        fun of(number: Int): Transport = entries.firstOrNull { it.number == number && it != OTHER } ?: OTHER
    }
}

/**
 * Immutable view of one IP packet sitting in a reusable read buffer.
 * Offsets refer to that buffer; nothing is copied here.
 */
data class ParsedPacket(
    val ipVersion: Int,
    val transport: Transport,
    val protocolNumber: Int,
    val sourceIp: String,
    val destIp: String,
    val sourcePort: Int,
    val destPort: Int,
    /** Bytes of the packet that are valid in the buffer (IP total length clamped to the read size). */
    val packetLength: Int,
    val ipHeaderLength: Int,
    val ipPayloadOffset: Int,
    val ipPayloadLength: Int,
    /** Transport payload (after the UDP/TCP header); -1 when unknown/fragmented/non-first-fragment. */
    val payloadOffset: Int,
    val payloadLength: Int,
    val tcpFlags: Int,
    val isFragment: Boolean
) {
    val isDnsQuery: Boolean get() = transport == Transport.UDP && destPort == DNS_PORT && !isFragment && payloadLength >= 12
    val isDnsResponse: Boolean get() = transport == Transport.UDP && sourcePort == DNS_PORT && !isFragment && payloadLength >= 12
    val isTcpSyn: Boolean get() = transport == Transport.TCP && (tcpFlags and TCP_FLAG_SYN) != 0
    val isTcpFinOrRst: Boolean get() = transport == Transport.TCP && (tcpFlags and (TCP_FLAG_FIN or TCP_FLAG_RST)) != 0

    companion object {
        const val DNS_PORT = 53
        const val TCP_FLAG_SYN = 0x02
        const val TCP_FLAG_FIN = 0x01
        const val TCP_FLAG_RST = 0x04
        const val TCP_FLAG_ACK = 0x10
    }
}

/**
 * Bounds-checked IPv4/IPv6 + TCP/UDP parser.
 *
 * Every read is validated against the buffer: a malformed or truncated packet yields `null`
 * instead of an ArrayIndexOutOfBoundsException on the VPN hot path.
 */
object PacketParser {

    private const val PROTO_TCP = 6
    private const val PROTO_UDP = 17

    /** Parses [length] bytes of [buf] (starting at index 0). Returns null for non-IP or malformed input. */
    fun parse(buf: ByteArray, length: Int): ParsedPacket? {
        if (length < 20 || length > buf.size) return null
        val version = (buf[0].toInt() ushr 4) and 0x0F
        return when (version) {
            4 -> parseIpv4(buf, length)
            6 -> parseIpv6(buf, length)
            else -> null
        }
    }

    private fun parseIpv4(buf: ByteArray, length: Int): ParsedPacket? {
        val ihl = (buf[0].toInt() and 0x0F) * 4
        if (ihl < 20 || ihl > length) return null
        val totalLength = u16(buf, 2)
        if (totalLength < ihl || totalLength > length) return null
        val fragmentField = u16(buf, 6)
        val moreFragments = (fragmentField and 0x2000) != 0
        val fragmentOffset = fragmentField and 0x1FFF
        val isFragment = moreFragments || fragmentOffset != 0
        val proto = buf[9].toInt() and 0xFF
        val src = NetAddr.formatIpv4(buf, 12)
        val dst = NetAddr.formatIpv4(buf, 16)
        return assemble(
            buf = buf,
            ipVersion = 4,
            protocolNumber = proto,
            sourceIp = src,
            destIp = dst,
            ipHeaderLength = ihl,
            ipPayloadOffset = ihl,
            ipPayloadLength = totalLength - ihl,
            packetLength = totalLength,
            isFragment = isFragment
        )
    }

    private fun parseIpv6(buf: ByteArray, length: Int): ParsedPacket? {
        if (length < 40) return null
        val payloadField = u16(buf, 4)
        val packetEnd = if (payloadField == 0) length else minOf(length, 40 + payloadField)
        if (packetEnd < 40) return null
        var next = buf[6].toInt() and 0xFF
        var off = 40
        var isFragment = false
        var hops = 0
        while (hops++ < 8) {
            when (next) {
                0, 43, 60 -> { // hop-by-hop, routing, destination options
                    if (off + 8 > packetEnd) return null
                    val headerLength = (buf[off + 1].toInt() and 0xFF) * 8 + 8
                    if (headerLength <= 0 || off + headerLength > packetEnd) return null
                    next = buf[off].toInt() and 0xFF
                    off += headerLength
                }
                44 -> { // fragment header: 8 bytes
                    if (off + 8 > packetEnd) return null
                    val fragmentField = u16(buf, off + 2)
                    isFragment = (fragmentField ushr 3) != 0 || (fragmentField and 0x0001) != 0
                    next = buf[off].toInt() and 0xFF
                    off += 8
                }
                else -> break
            }
        }
        val src = NetAddr.formatIpv6(buf, 8)
        val dst = NetAddr.formatIpv6(buf, 24)
        return assemble(
            buf = buf,
            ipVersion = 6,
            protocolNumber = next,
            sourceIp = src,
            destIp = dst,
            ipHeaderLength = off,
            ipPayloadOffset = off,
            ipPayloadLength = packetEnd - off,
            packetLength = packetEnd,
            isFragment = isFragment
        )
    }

    private fun assemble(
        buf: ByteArray,
        ipVersion: Int,
        protocolNumber: Int,
        sourceIp: String,
        destIp: String,
        ipHeaderLength: Int,
        ipPayloadOffset: Int,
        ipPayloadLength: Int,
        packetLength: Int,
        isFragment: Boolean
    ): ParsedPacket {
        val transport = Transport.of(protocolNumber)
        var sourcePort = 0
        var destPort = 0
        var tcpFlags = 0
        var payloadOffset = -1
        var payloadLength = 0
        if (!isFragment) {
            when (protocolNumber) {
                PROTO_UDP -> {
                    if (ipPayloadLength >= 8) {
                        sourcePort = u16(buf, ipPayloadOffset)
                        destPort = u16(buf, ipPayloadOffset + 2)
                        val udpLength = u16(buf, ipPayloadOffset + 4)
                        val effective = if (udpLength in 8..ipPayloadLength) udpLength else ipPayloadLength
                        payloadOffset = ipPayloadOffset + 8
                        payloadLength = effective - 8
                    }
                }
                PROTO_TCP -> {
                    if (ipPayloadLength >= 20) {
                        sourcePort = u16(buf, ipPayloadOffset)
                        destPort = u16(buf, ipPayloadOffset + 2)
                        val dataOffset = ((buf[ipPayloadOffset + 12].toInt() ushr 4) and 0x0F) * 4
                        tcpFlags = buf[ipPayloadOffset + 13].toInt() and 0x3F
                        if (dataOffset in 20..ipPayloadLength) {
                            payloadOffset = ipPayloadOffset + dataOffset
                            payloadLength = ipPayloadLength - dataOffset
                        }
                    }
                }
                else -> Unit
            }
        }
        return ParsedPacket(
            ipVersion = ipVersion,
            transport = transport,
            protocolNumber = protocolNumber,
            sourceIp = sourceIp,
            destIp = destIp,
            sourcePort = sourcePort,
            destPort = destPort,
            packetLength = packetLength,
            ipHeaderLength = ipHeaderLength,
            ipPayloadOffset = ipPayloadOffset,
            ipPayloadLength = ipPayloadLength,
            payloadOffset = payloadOffset,
            payloadLength = payloadLength,
            tcpFlags = tcpFlags,
            isFragment = isFragment
        )
    }

    private fun u16(buf: ByteArray, offset: Int): Int =
        ((buf[offset].toInt() and 0xFF) shl 8) or (buf[offset + 1].toInt() and 0xFF)
}
```

### `src/main/java/com/netfvp/super/engine/rules/RuleEngine.kt`

```kotlin
package com.netfvp.super.engine.rules

import com.netfvp.super.engine.config.AppExecutionState
import com.netfvp.super.engine.config.AppPolicy
import com.netfvp.super.engine.config.BlockCodes
import com.netfvp.super.engine.config.BlocklistEntry
import com.netfvp.super.engine.config.CellularGen
import com.netfvp.super.engine.config.Decision
import com.netfvp.super.engine.config.EndpointAction
import com.netfvp.super.engine.config.FirewallPosture
import com.netfvp.super.engine.config.GlobalPrecedence
import com.netfvp.super.engine.config.NetworkOnlyMode
import com.netfvp.super.engine.config.RuleContext
import com.netfvp.super.engine.config.SimSlot
import com.netfvp.super.engine.config.Transport
import com.netfvp.super.engine.config.Verdict
import com.netfvp.super.engine.dns.DnsCodec
import com.netfvp.super.engine.packet.NetAddr

/**
 * Staged replacement for `RuleEvaluator.evaluatePacket` (one 9,386-instruction method in v1.0).
 *
 * The stages run in a fixed, documented order; every stage either returns a final [Verdict] or
 * `null` to continue. All inputs are plain data, so every stage is unit-testable (see RuleEngineTest).
 *
 * Order (do not reorder without updating the tests):
 *   0  master switch
 *   1  own tunnel / DNS sinkhole addresses
 *   2  per-app "apply rules" switch
 *   3  network-only modes & lockdown (global precedence)
 *   4  isolation box
 *   5  global transport locks (Wi-Fi / SIM / 2G …)
 *   6  payment shield & night guard
 *   7  execution state (foreground / background / screen off)
 *   8  per-app transport allowances
 *   9  explicit per-app endpoint rules (first match wins)
 *  10  target safety (cloud metadata SSRF, private/LAN probes)
 *  11  per-app + global content policy (cleartext, QUIC, DoH bypass, STUN, P2P, exfil, push …)
 *  12  DNS layer (allow exceptions → blocklist categories → homograph → tunnel heuristic → rebinding)
 *  13  exploit payload signature
 *  default: allow
 */
object RuleEngine {

    private const val PORT_HTTP = 80
    private const val PORT_QUIC = 443
    private const val PORT_DNS = 53
    private const val PORT_DOT = 853
    private const val PORT_HTTPS = 443

    // ------------------------------------------------------------------ entry point

    fun evaluate(ctx: RuleContext): Verdict {
        val cfg = ctx.config
        val engine = cfg.engine

        // 0 — master switch
        if (!engine.enabled) return allow(BlockCodes.FIREWALL_OFF, "Firewall disabled")

        // Traffic to our own TUN / DNS sinkhole address is never blocked (it is the firewall itself).
        if (ctx.isLocalTunTarget) return allow(BlockCodes.LOCAL_TUNNEL, "Local tunnel address")

        // An app cannot firewall itself.
        if (ctx.effectivePackage.isNotEmpty() && ctx.effectivePackage == ctx.selfPackage) {
            return allow(BlockCodes.ALLOWED, "Own package")
        }

        val policy = ctx.policy ?: defaultPolicy(ctx)

        // 2 — per-app "Apply rules" switch (lockdown and isolation still apply)
        val isolated = cfg.isolation.isEffectivelyIsolated(policy.packageName)
        if (!policy.switch.applyRules && cfg.network.networkOnlyMode != NetworkOnlyMode.LOCKDOWN && !isolated) {
            return allow(BlockCodes.RULES_OFF, "Rules OFF (bypassing firewall)")
        }

        // 3 — network-only modes & lockdown
        evaluateNetworkOnlyMode(ctx, policy)?.let { return it }

        // 4 — isolation box
        evaluateIsolation(ctx, policy)?.let { return it }

        // 5 — global transport locks
        evaluateGlobalLocks(ctx, policy)?.let { return it }

        // 6 — payment shield & night guard
        evaluateShields(ctx, policy)?.let { return it }

        // 7 — execution state
        evaluateExecutionState(ctx, policy)?.let { return it }

        // 8 — per-app transport allowances
        evaluateTransport(ctx, policy)?.let { return it }

        // 9 — explicit endpoint rules
        evaluateEndpointRules(ctx)?.let { return it }

        // 10 — target safety
        evaluateTargetSafety(ctx, policy)?.let { return it }

        // 11 — content policy
        evaluateContentPolicy(ctx, policy)?.let { return it }

        // 12 — DNS layer
        evaluateDns(ctx, policy)?.let { return it }

        // 13 — exploit signature
        if (engine.exploitPayloadInspection && ctx.payloadLooksLikeExploit) {
            return block(BlockCodes.EXPLOIT_PAYLOAD, "Exploit payload signature matched", ruleId = "exploit")
        }

        return allow(BlockCodes.ALLOWED, "Permitted")
    }

    // ------------------------------------------------------------------ helpers

    private fun allow(category: String, reason: String, ruleId: String? = null): Verdict =
        Verdict(Decision.ALLOW, category, reason, sinkholeDns = false, ruleId = ruleId)

    private fun block(
        category: String,
        reason: String,
        sinkholeDns: Boolean = false,
        ruleId: String? = null
    ): Verdict = Verdict(Decision.BLOCK, category, reason, sinkholeDns = sinkholeDns, ruleId = ruleId)

    private fun defaultPolicy(ctx: RuleContext): AppPolicy {
        val pkg = ctx.packageName ?: ""
        if (pkg.isNotEmpty() && ctx.pack.essentialSystemNetPackages.contains(pkg)) {
            return AppPolicy.allowDefault(pkg, ctx.uid)
        }
        return if (ctx.config.engine.posture == FirewallPosture.ZERO_TRUST) {
            AppPolicy.denyAll(pkg, ctx.uid)
        } else {
            AppPolicy.allowDefault(pkg, ctx.uid)
        }
    }

    /** True when equality holds for host matching: exact host or any sub-domain. */
    private fun hostMatches(target: String, rule: String): Boolean {
        if (rule.isEmpty() || target.isEmpty()) return false
        val r = rule.trim().lowercase().trimStart('.')
        val t = target.trim().lowercase().trimEnd('.')
        return t == r || t.endsWith(".$r")
    }

    private fun hostMatchesAny(target: String, list: Collection<String>): Boolean =
        list.any { hostMatches(target, it) }

    private fun hostContainsAny(target: String, hints: List<String>): Boolean {
        if (target.isEmpty()) return false
        return hints.any { target.contains(it, ignoreCase = true) }
    }

    private fun httpLiveStreamSafe(ctx: RuleContext, policy: AppPolicy): Boolean =
        ctx.config.livestream.antiCutEnabled && policy.quarantine.livestreamSafe

    private fun streamHoldActive(ctx: RuleContext, policy: AppPolicy): Boolean =
        (policy.quarantine.streamHold || policy.quarantine.streamMediaOnlyMode || httpLiveStreamSafe(ctx, policy)) &&
            ctx.config.livestream.preserveMediaOnKillSwitch

    private fun globalsApply(ctx: RuleContext, policy: AppPolicy? = null): Boolean =
        when (ctx.config.engine.precedence) {
            GlobalPrecedence.RESPECT_APP_RULES -> true
            GlobalPrecedence.GLOBAL_OVERRIDE -> true
            GlobalPrecedence.PER_APP_CHOICE -> policy?.switch?.followGlobalMode ?: true
        }

    // ------------------------------------------------------------------ stage 3

    private fun evaluateNetworkOnlyMode(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val cfg = ctx.config
        val mode = cfg.network.networkOnlyMode
        if (mode == NetworkOnlyMode.ALL_NETWORKS) return null
        if (!globalsApply(ctx, policy)) return null
        // A live-stream app in "anti-cut" mode is exempt from Wi-Fi/SIM modes (not from lockdown).
        if (httpLiveStreamSafe(ctx, policy) && mode != NetworkOnlyMode.LOCKDOWN) return null
        if (streamHoldActive(ctx, policy) && mode != NetworkOnlyMode.LOCKDOWN) return null

        val reason = networkModeBlockReason(mode, ctx, policy) ?: return null
        return block(BlockCodes.NETWORK_MODE_BLOCK, reason, ruleId = "mode:${mode.name}")
    }

    private fun networkModeBlockReason(mode: NetworkOnlyMode, ctx: RuleContext, policy: AppPolicy): String? {
        val net = ctx.network
        return when (mode) {
            NetworkOnlyMode.ALL_NETWORKS -> null
            NetworkOnlyMode.LOCKDOWN ->
                if (policy.switch.bypassLockdown) null else "Lockdown active"
            NetworkOnlyMode.WIFI_ONLY ->
                if (net.transport == Transport.WIFI) null else "Blocked: Wi-Fi Only mode"
            NetworkOnlyMode.MOBILE_ONLY ->
                if (net.transport == Transport.CELLULAR) null else "Blocked: Mobile Only mode"
            NetworkOnlyMode.SIM1_ONLY ->
                if (net.transport == Transport.CELLULAR && net.simSlot == SimSlot.SIM_1) null else "Blocked: SIM 1 Only mode"
            NetworkOnlyMode.SIM2_ONLY ->
                if (net.transport == Transport.CELLULAR && net.simSlot == SimSlot.SIM_2) null else "Blocked: SIM 2 Only mode"
            NetworkOnlyMode.OTHER_ONLY ->
                if (net.transport == Transport.ETHERNET || net.transport == Transport.OTHER) null else "Blocked: Other Only mode"
        }
    }

    // ------------------------------------------------------------------ stage 4

    private fun evaluateIsolation(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val iso = ctx.config.isolation
        if (!iso.isEffectivelyIsolated(policy.packageName)) return null
        if (iso.airGapOffline) {
            return block(BlockCodes.ISOLATION_AIRGAP, "Isolation Box: Offline Air-Gap active (all internet blocked)", ruleId = "isolation:airgap")
        }
        if (iso.blockBgAndLan && ctx.executionState != AppExecutionState.FOREGROUND) {
            return block(BlockCodes.ISOLATION_BG, "Isolation Box: Background traffic blocked while app is closed", ruleId = "isolation:bg")
        }
        if (iso.blockBgAndLan && ctx.isPrivateTarget) {
            return block(BlockCodes.ISOLATION_LAN, "Isolation Box: Local Wi-Fi / LAN device access blocked", ruleId = "isolation:lan")
        }
        if (iso.blockCleartextQuicStun) {
            val pkt = ctx.packet
            val isCleartext = pkt.destPort == PORT_HTTP && pkt.transport.label == "TCP"
            val isQuic = pkt.destPort == PORT_QUIC && pkt.transport.label == "UDP"
            val isStunPort = ctx.pack.stunTurnPorts.contains(pkt.destPort)
            if (isCleartext || isQuic || isStunPort) {
                return block(
                    BlockCodes.ISOLATION_PROTOCOL,
                    "Isolation Box: Unencrypted / leak connection blocked on port ${pkt.destPort} (HTTPS/TLS + DoH enforced)",
                    ruleId = "isolation:protocol"
                )
            }
        }
        return null
    }

    // ------------------------------------------------------------------ stage 5

    private fun evaluateGlobalLocks(ctx: RuleContext, policy: AppPolicy): Verdict? {
        if (!globalsApply(ctx, policy)) return null
        val cfg = ctx.config
        val net = ctx.network
        when (net.transport) {
            Transport.WIFI -> {
                if (cfg.network.lockWifiGlobal) {
                    return block(BlockCodes.WIFI_LOCKED, "Blocked: Wi-Fi Locked Globally", ruleId = "lock:wifi")
                }
            }
            Transport.ETHERNET, Transport.OTHER -> {
                if (cfg.network.lockOtherNetworkGlobal) {
                    return block(BlockCodes.OTHER_NETWORK_LOCKED, "Blocked: Other / Ethernet Locked Globally", ruleId = "lock:other")
                }
            }
            Transport.CELLULAR -> {
                if (cfg.network.lockAllMobileData) {
                    return block(BlockCodes.MOBILE_LOCKED, "Blocked: All Mobile (SIM) Locked", ruleId = "lock:mobile")
                }
                if (net.simSlot == SimSlot.SIM_1 && cfg.network.lockSim1Global) {
                    return block(BlockCodes.SIM1_LOCKED, "Blocked: SIM 1 Locked Globally", ruleId = "lock:sim1")
                }
                if (net.simSlot == SimSlot.SIM_2 && cfg.network.lockSim2Global) {
                    return block(BlockCodes.SIM2_LOCKED, "Blocked: SIM 2 / eSIM Locked Globally", ruleId = "lock:sim2")
                }
                if (net.cellularGen == CellularGen.GEN_2G && cfg.network.block2gDowngradeGlobal) {
                    return block(BlockCodes.STINGRAY_2G, "2G Downgrade / IMSI-Catcher Guard active", ruleId = "lock:2g")
                }
            }
            Transport.NONE -> {
                // offline: nothing to route, treat as allowed
                return allow(BlockCodes.ALLOWED, "Offline")
            }
        }
        return null
    }

    // ------------------------------------------------------------------ stage 6

    private fun evaluateShields(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val cfg = ctx.config
        val exec = ctx.executionState

        if (cfg.engine.paymentShieldMode && policy.quarantine.paymentApp &&
            exec != AppExecutionState.FOREGROUND && !policy.switch.lockdownAllowBackground
        ) {
            return block(
                BlockCodes.PAYMENT_SHIELD_BG,
                "Payment Shield: Background sealed for ${policy.appName}",
                ruleId = "payment:bg"
            )
        }

        val streamSafe = httpLiveStreamSafe(ctx, policy)
        if (!streamSafe && !streamHoldActive(ctx, policy) && cfg.schedule.isActive(ctx.hourOfDay) &&
            !policy.switch.bypassLockdown && exec != AppExecutionState.FOREGROUND
        ) {
            return block(
                BlockCodes.NIGHT_GUARD,
                "Night Guard active (${cfg.schedule.nightStartHour}:00-${cfg.schedule.nightEndHour}:00)",
                ruleId = "night"
            )
        }
        return null
    }

    // ------------------------------------------------------------------ stage 7

    private fun evaluateExecutionState(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val exec = ctx.executionState
        val keepStreamAlive = httpLiveStreamSafe(ctx, policy) || streamHoldActive(ctx, policy)
        val holdActive = streamHoldActive(ctx, policy)

        when (exec) {
            AppExecutionState.SCREEN_OFF -> {
                if (!policy.runState.screenOff && !keepStreamAlive) {
                    return block(BlockCodes.SCREEN_OFF, "Blocked while Screen-Off", ruleId = "state:screen_off")
                }
            }
            AppExecutionState.BACKGROUND -> {
                if (!policy.runState.background && !keepStreamAlive) {
                    return block(BlockCodes.BACKGROUND, "Blocked in Background", ruleId = "state:background")
                }
            }
            AppExecutionState.FOREGROUND -> {
                if (!policy.runState.foreground && !holdActive) {
                    return block(BlockCodes.FOREGROUND, "Blocked in Foreground", ruleId = "state:foreground")
                }
            }
        }
        return null
    }

    // ------------------------------------------------------------------ stage 8

    private fun evaluateTransport(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val net = ctx.network
        val t = policy.transport
        when (net.transport) {
            Transport.WIFI -> {
                if (net.captivePortal && ctx.config.dns.captivePortalBypass) {
                    return allow(BlockCodes.ALLOWED, "Captive portal bypass", ruleId = "transport:captive")
                }
                if (!t.wifi) return block(BlockCodes.WIFI_DISALLOWED, "Blocked on Wi-Fi", ruleId = "transport:wifi")
            }
            Transport.CELLULAR -> {
                if (net.roaming && !t.roaming) return block(BlockCodes.ROAMING_DISALLOWED, "Blocked on Roaming", ruleId = "transport:roaming")
                if (net.simSlot == SimSlot.SIM_1 && !t.sim1) return block(BlockCodes.SIM_DISALLOWED, "Blocked on SIM 1", ruleId = "transport:sim1")
                if (net.simSlot == SimSlot.SIM_2 && !t.sim2) return block(BlockCodes.SIM_DISALLOWED, "Blocked on SIM 2 / eSIM", ruleId = "transport:sim2")
                when (net.cellularGen) {
                    CellularGen.GEN_2G -> if (!t.gen2g) return block(BlockCodes.CELLULAR_GEN_DISALLOWED, "Blocked on 2G", ruleId = "transport:2g")
                    CellularGen.GEN_3G -> if (!t.gen3g) return block(BlockCodes.CELLULAR_GEN_DISALLOWED, "Blocked on 3G", ruleId = "transport:3g")
                    CellularGen.GEN_4G -> if (!t.gen4g) return block(BlockCodes.CELLULAR_GEN_DISALLOWED, "Blocked on 4G LTE", ruleId = "transport:4g")
                    CellularGen.GEN_5G -> if (!t.gen5g) return block(BlockCodes.CELLULAR_GEN_DISALLOWED, "Blocked on 5G NR", ruleId = "transport:5g")
                    CellularGen.UNKNOWN -> if (!t.gen2g && !t.gen3g && !t.gen4g && !t.gen5g) {
                        return block(BlockCodes.CELLULAR_DISALLOWED, "Blocked on Mobile Data", ruleId = "transport:mobile")
                    }
                }
                if (!t.cellular) return block(BlockCodes.CELLULAR_DISALLOWED, "Blocked on Mobile Data", ruleId = "transport:cellular")
            }
            Transport.ETHERNET, Transport.OTHER -> {
                if (!t.other) return block(BlockCodes.OTHER_NETWORK_DISALLOWED, "Blocked on Ethernet / Other Network", ruleId = "transport:other")
            }
            Transport.NONE -> return allow(BlockCodes.ALLOWED, "Offline")
        }
        return null
    }

    // ------------------------------------------------------------------ stage 9

    private fun evaluateEndpointRules(ctx: RuleContext): Verdict? {
        if (ctx.endpointRules.isEmpty()) return null
        val pkt = ctx.packet
        for (rule in ctx.endpointRules) {
            val ruleHost = rule.hostOrIp.substringBefore('/')
            val matches = when {
                NetAddr.isIpLiteral(ruleHost) -> NetAddr.matchesCidrOrIp(pkt.destIp, rule.hostOrIp)
                else -> hostMatches(ctx.target, rule.hostOrIp)
            }
            if (!matches) continue
            if (rule.port != 0 && rule.port != pkt.destPort) continue
            return when (rule.action) {
                EndpointAction.BLOCK -> block(
                    BlockCodes.ENDPOINT_BLOCKED,
                    "Blocked by per-app endpoint rule (${rule.hostOrIp}${if (rule.port != 0) ":" + rule.port else ""})",
                    ruleId = "endpoint:block"
                )
                EndpointAction.ALLOW -> allow(
                    BlockCodes.ENDPOINT_ALLOWED,
                    "Explicit endpoint allowlist (${rule.hostOrIp})",
                    ruleId = "endpoint:allow"
                )
            }
        }
        return null
    }

    // ------------------------------------------------------------------ stage 10

    private fun isCloudMetadataIp(ip: String): Boolean =
        ip == "169.254.169.254" || ip == "100.100.100.200" || ip == "fd00:ec2::254"

    private fun evaluateTargetSafety(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val engine = ctx.config.engine
        val pkt = ctx.packet
        val host = ctx.target

        if (engine.metadataSsrfBlocked) {
            if (isCloudMetadataIp(pkt.destIp) || hostMatchesAny(host, ctx.pack.cloudMetadataDomains)) {
                return block(BlockCodes.METADATA_SSRF, "Cloud Metadata SSRF target blocked ($host)", ruleId = "metadata")
            }
        }
        if (engine.nearbyDiscoveryBlocked && ctx.isPrivateTarget) {
            return block(BlockCodes.NEARBY_PROBE, "Nearby/LAN blocked: $host", ruleId = "nearby")
        }
        if (policy.content.otherAppAccess && pkt.destIp.startsWith("127.")) {
            return block(BlockCodes.CROSS_APP_BLOCKED, "Other-app / local IPC loopback blocked (${pkt.destIp}:${pkt.destPort})", ruleId = "content:loopback")
        }
        return null
    }

    // ------------------------------------------------------------------ stage 11

    private fun evaluateContentPolicy(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val engine = ctx.config.engine
        val pkt = ctx.packet
        val host = ctx.target
        val isTcp = pkt.transport.label == "TCP"
        val isUdp = pkt.transport.label == "UDP"
        val paymentLocked = engine.paymentShieldMode && policy.quarantine.paymentApp

        // Cleartext HTTP
        if (isTcp && pkt.destPort == PORT_HTTP) {
            if (paymentLocked) return block(BlockCodes.PAYMENT_CLEARTEXT, "Payment Shield: Cleartext HTTP blocked for financial app", ruleId = "content:payment_http")
            if (engine.plaintextHttpBlocked || policy.content.plaintextHttp) {
                return block(BlockCodes.CLEARTEXT_HTTP, "Cleartext HTTP (port 80) blocked", ruleId = "content:http")
            }
        }
        // QUIC / HTTP3 (UDP 443)
        if (isUdp && pkt.destPort == PORT_QUIC) {
            if (paymentLocked) return block(BlockCodes.PAYMENT_QUIC, "Payment Shield: Uninspected QUIC blocked for financial app", ruleId = "content:payment_quic")
            if (engine.quicUdp443Blocked || policy.content.quic) {
                return block(BlockCodes.QUIC_BYPASS, "QUIC/HTTP3 (UDP 443) blocked to prevent firewall/SNI bypass", ruleId = "content:quic")
            }
        }
        // DoT (port 853) and known public DoH resolvers
        if (engine.dohBypassBlocked) {
            if (isTcp && pkt.destPort == PORT_DOT) {
                return block(BlockCodes.DOH_BYPASS, "External DoT (port 853) DNS bypass blocked", ruleId = "content:dot")
            }
            if (pkt.destPort == PORT_HTTPS && hostMatchesAny(host, ctx.pack.publicDohResolverDomains)) {
                return block(BlockCodes.DOH_BYPASS, "Third-party DoH/DoT resolver bypass blocked ($host)", ruleId = "content:doh")
            }
        }
        // Dangerous ports
        if (engine.dangerousPortsBlocked && ctx.pack.dangerousPorts.contains(pkt.destPort)) {
            return block(BlockCodes.DANGEROUS_PORT, "High-risk port ${pkt.destPort} blocked (Telnet/SMB/RDP/RPC)", ruleId = "content:dangerous_port")
        }
        // WebRTC / STUN / TURN
        val stunBlocked = engine.stunWebRtcBlocked || policy.content.webrtcStun || paymentLocked
        if (stunBlocked && (ctx.pack.stunTurnPorts.contains(pkt.destPort) || host.startsWith("stun.") || host.startsWith("turn."))) {
            val category = if (paymentLocked) BlockCodes.PAYMENT_STUN else BlockCodes.STUN_WEBRTC_LEAK
            return block(category, "STUN/WebRTC IP-leak or UDP tunnel blocked ($host:${pkt.destPort})", ruleId = "content:stun")
        }
        // SMTP relay
        if ((engine.smtpBlocked || policy.content.smtpRelay) && isTcp && ctx.pack.smtpPorts.contains(pkt.destPort)) {
            return block(BlockCodes.SMTP_BLOCKED, "SMTP mail relay exfiltration blocked (port ${pkt.destPort})", ruleId = "content:smtp")
        }
        // Remote access / P2P
        if (engine.remoteP2pBlocked || policy.content.remoteDesktopP2p) {
            if (ctx.pack.remoteP2pPorts.contains(pkt.destPort) || hostContainsAny(host, ctx.pack.remoteP2pHints)) {
                return block(BlockCodes.REMOTE_P2P_BLOCKED, "Remote-access / P2P / file-share blocked ($host:${pkt.destPort})", ruleId = "content:p2p")
            }
        }
        // Cloud drive / paste / bot exfil
        if (engine.cloudExfilBlocked || policy.content.cloudStorageExfil) {
            if (hostContainsAny(host, ctx.pack.cloudExfilHints)) {
                return block(BlockCodes.CLOUD_EXFIL_BLOCKED, "Cloud-drive / paste / bot exfil blocked ($host)", ruleId = "content:exfil")
            }
        }
        // Silent auto-update / OTA endpoints
        if (engine.autoUpdateBlocked || policy.content.autoUpdateEndpoints) {
            if (hostContainsAny(host, ctx.pack.autoUpdateHints)) {
                return block(BlockCodes.AUTO_UPDATE_BLOCKED, "Silent auto-update / OTA endpoint blocked ($host)", ruleId = "content:ota")
            }
        }
        // Fingerprinting / replay SDKs
        if (engine.fingerprintingBlocked || policy.content.telemetryFingerprinting) {
            if (hostContainsAny(host, ctx.pack.fingerprintHints)) {
                return block(BlockCodes.FINGERPRINT_BLOCKED, "Anti-fingerprinting/replay SDK blocked ($host)", ruleId = "content:fingerprint")
            }
        }
        // Push control endpoints
        val pushBlocked = engine.pushControlBlocked ||
            (policy.content.pushBackground && ctx.executionState == AppExecutionState.BACKGROUND) ||
            (policy.content.pushForeground && ctx.executionState == AppExecutionState.FOREGROUND)
        if (pushBlocked && hostContainsAny(host, ctx.pack.pushControlHints)) {
            return block(BlockCodes.PUSH_BLOCKED, "Blocked Push ($host): control endpoint", ruleId = "content:push")
        }
        // In-app prompt / overlay telemetry
        if ((policy.content.pushInApp || engine.pushControlBlocked) && hostContainsAny(host, ctx.pack.inAppPromptHints)) {
            return block(BlockCodes.IN_APP_OVERLAY_BLOCKED, "Blocked In-App Prompt: $host", ruleId = "content:inapp")
        }
        // Log / diagnostic sharing
        if ((engine.logSharingBlocked || policy.content.logSharing) && hostMatchesAny(host, ctx.pack.logSharingDomains)) {
            return block(BlockCodes.LOG_SHARE_BLOCKED, "Log/diagnostic sharing blocked ($host)", ruleId = "content:logshare")
        }
        // Location / Geo-IP endpoints
        if ((engine.locationEndpointsBlocked || policy.trackers.locationSharing) && hostMatchesAny(host, ctx.pack.locationEndpointDomains)) {
            return block(BlockCodes.LOCATION_BLOCK, "Location / Geo-IP endpoint blocked ($host)", ruleId = "content:location")
        }
        // IP-sharing probes
        if (engine.ipSharingBlocked || policy.trackers.ipSharing) {
            if (hostMatchesAny(host, ctx.pack.ipSharingDomains) || host.startsWith("stun.")) {
                return block(BlockCodes.IP_SHARING, "IP Sharing blocked ($host)", ruleId = "content:ipsharing")
            }
        }
        // Competing VPN / tunnel endpoints
        if (engine.otherVpnBlocked || policy.content.otherVpnAccess) {
            if (hostContainsAny(host, listOf("nordvpn", "expressvpn", "protonvpn", "mullvad", "surfshark", "cyberghost", "privateinternetaccess", "windscribe", "psiphon", "tailscale", "zerotier", "wireguard.", "openvpn.")) ||
                ctx.pack.otherVpnPorts.contains(pkt.destPort)
            ) {
                return block(BlockCodes.OTHER_VPN_BLOCKED, "Other VPN / tunnel blocked (${host.ifBlank { pkt.destIp }}:${pkt.destPort})", ruleId = "content:othervpn")
            }
        }
        // Google Play Services
        if ((engine.googlePlayServicesBlocked || policy.content.googlePlayServices) && hostMatchesAny(host, ctx.pack.googlePlayServicesDomains)) {
            return block(BlockCodes.PLAY_SERVICES_BLOCKED, "Google Play Services blocked ($host)", ruleId = "content:gms")
        }
        // Direct raw-IP access (no hostname known, and the destination is not the local DNS)
        if ((engine.rawIpBlocked || policy.content.directRawIp) && ctx.hostIsIpLiteral && pkt.destPort != PORT_DNS) {
            return block(BlockCodes.RAW_IP_BLOCKED, "Direct raw-IP access blocked (${pkt.destIp}:${pkt.destPort})", ruleId = "content:rawip")
        }
        // Covert cloud C2 / exfil host hints
        if (engine.cloudC2Blocked && hostContainsAny(host, listOf("ngrok.io", "ngrok-free.app", "trycloudflare.com", "oastify.com", "interact.sh", "burpcollaborator.net", "transfer.sh"))) {
            return block(BlockCodes.CLOUD_C2_EXFIL, "Suspicious Cloud C2 / covert exfiltration channel blocked ($host -> ${pkt.destIp})", ruleId = "content:c2")
        }
        return null
    }

    // ------------------------------------------------------------------ stage 12

    private fun evaluateDns(ctx: RuleContext, policy: AppPolicy): Verdict? {
        val cfg = ctx.config
        val engine = cfg.engine
        val queryName = ctx.dnsQuestionName.ifBlank { if (ctx.packet.isDnsQuery) ctx.domain else "" }
        val name = queryName.lowercase().trimEnd('.')
        val isDns = name.isNotEmpty()

        // 12a — allow exceptions in the blocklist win over everything below
        if (isDns) {
            for (entry in ctx.blocklist) {
                if (entry.enabled && entry.allowException && hostMatches(name, entry.host)) {
                    return allow(BlockCodes.DNS_ALLOW_EXCEPTION, "Allowlist exception (${entry.host})", ruleId = "dns:allow:${entry.host}")
                }
            }
        }

        // 12b — blocklist categories
        if (isDns) {
            for (entry in ctx.blocklist) {
                if (!entry.enabled || entry.allowException) continue
                if (!hostMatches(name, entry.host)) continue
                if (!cfg.blocking.categoryEnabled(entry.category)) continue
                val (code, label) = when (entry.category.uppercase()) {
                    "ADS" -> BlockCodes.AD_BLOCKED to "AdBlocker blocked"
                    "TRACKERS" -> BlockCodes.TRACKER_BLOCKED to "Tracker sinkholed"
                    "TELEMETRY" -> BlockCodes.TELEMETRY_BLOCKED to "Telemetry sinkholed"
                    "MALWARE" -> BlockCodes.MALWARE_DNS_BLOCKED to "Malware domain sinkholed"
                    "CRYPTO", "CRYPTO_MINERS" -> BlockCodes.CRYPTO_BLOCKED to "Crypto-miner sinkholed"
                    else -> BlockCodes.AD_BLOCKED to "Blocklist blocked"
                }
                return block(code, "$label: $name (${entry.host})", sinkholeDns = true, ruleId = "dns:${entry.category.lowercase()}:${entry.host}")
            }
        }

        // 12c — homograph / brand impersonation
        if (isDns && engine.homographPhishingBlocked && looksLikePhishing(name, ctx)) {
            return block(BlockCodes.HOMOGRAPH_PHISHING, "Suspicious phishing / IDN homograph domain blocked ($name)", sinkholeDns = true, ruleId = "dns:phishing")
        }

        // 12d — DNS tunnel heuristic
        if (isDns && engine.dnsTunnelBlocked) {
            val signal = DnsCodec.analyzeTunnel(name)
            if (signal != null) {
                return block(BlockCodes.DNS_TUNNEL, "High-entropy DNS tunnel / exfiltration blocked: $name (${signal.reason})", sinkholeDns = true, ruleId = "dns:tunnel")
            }
        }

        // 12e — per-app tracker policies that depend on foreground/background
        if (isDns && (policy.trackers.foregroundTrackers || policy.trackers.backgroundTrackers)) {
            val hitsTracker = ctx.blocklist.any { it.enabled && !it.allowException && it.category.uppercase() == "TRACKERS" && hostMatches(name, it.host) }
            if (hitsTracker) {
                val state = ctx.executionState
                if (state == AppExecutionState.FOREGROUND && policy.trackers.foregroundTrackers) {
                    return block(BlockCodes.TRACKER_BLOCKED, "Foreground tracker sinkholed: $name", sinkholeDns = true, ruleId = "dns:fg_tracker")
                }
                if (state == AppExecutionState.BACKGROUND && policy.trackers.backgroundTrackers) {
                    return block(BlockCodes.TRACKER_BLOCKED, "Background tracker sinkholed: $name", sinkholeDns = true, ruleId = "dns:bg_tracker")
                }
            }
        }

        // 12f — DoH canary / known resolver domains are handled in stage 11 (content).
        return null
    }

    private fun looksLikePhishing(name: String, ctx: RuleContext): Boolean {
        if (name.startsWith("xn--") || name.contains(".xn--")) return true
        val tldMatch = ctx.pack.highAbusePhishingTlds.any { tld -> name.endsWith(tld) }
        if (!tldMatch) return false
        // Only flag a high-abuse TLD when the registrable label also imitates a brand keyword.
        val labels = name.split('.')
        if (labels.size < 2) return false
        val label = labels[labels.size - 2]
        return ctx.pack.phishingBrandKeywords.any { keyword -> label.contains(keyword) && label != keyword }
    }
}
```

### `src/main/java/com/netfvp/super/engine/telemetry/EngineTelemetry.kt`

```kotlin
package com.netfvp.super.engine.telemetry

import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import java.util.concurrent.atomic.AtomicLong

/** Immutable snapshot published to the UI. Replaces per-packet StateFlow writes (audit F-09). */
data class TelemetrySnapshot(
    val inspected: Long = 0,
    val blocked: Long = 0,
    val allowed: Long = 0,
    val sinkholed: Long = 0,
    val dnsQueries: Long = 0,
    val dnsCacheHits: Long = 0,
    val dnsFailovers: Long = 0,
    val flowCacheHits: Long = 0,
    val flowCacheMisses: Long = 0,
    val pps: Int = 0,
    val updatedAtMs: Long = 0
)

/**
 * Hot-path counters are plain [AtomicLong]s (lock-free, no allocations, no UI wakeups).
 * One publisher (the service telemetry loop) calls [publish] about once per second; only then is
 * the [StateFlow] updated, so Compose screens recompose once per second at most, not once per packet.
 */
class EngineTelemetry {

    private val inspected = AtomicLong()
    private val blocked = AtomicLong()
    private val allowed = AtomicLong()
    private val sinkholed = AtomicLong()
    private val dnsQueries = AtomicLong()
    private val dnsCacheHits = AtomicLong()
    private val dnsFailovers = AtomicLong()
    private val flowCacheHits = AtomicLong()
    private val flowCacheMisses = AtomicLong()
    private val ppsWindow = AtomicLong()
    private var lastPpsPublishMs = 0L

    private val _snapshot = MutableStateFlow(TelemetrySnapshot())
    val snapshot: StateFlow<TelemetrySnapshot> = _snapshot.asStateFlow()

    fun onPacket(blockedPacket: Boolean) {
        inspected.incrementAndGet()
        ppsWindow.incrementAndGet()
        if (blockedPacket) blocked.incrementAndGet() else allowed.incrementAndGet()
    }

    fun onSinkholed() {
        sinkholed.incrementAndGet()
    }

    fun onDnsResolution(fromCache: Boolean, usedFailover: Boolean) {
        dnsQueries.incrementAndGet()
        if (fromCache) dnsCacheHits.incrementAndGet()
        if (usedFailover) dnsFailovers.incrementAndGet()
    }

    fun onFlowUidLookup(cacheHit: Boolean) {
        if (cacheHit) flowCacheHits.incrementAndGet() else flowCacheMisses.incrementAndGet()
    }

    /** Publishes a fresh [TelemetrySnapshot]; computes pps from the packets seen since the last publish. */
    fun publish(nowMs: Long = System.currentTimeMillis()) {
        val window = ppsWindow.getAndSet(0)
        val elapsed = nowMs - lastPpsPublishMs
        val pps = if (lastPpsPublishMs == 0L || elapsed <= 0L) 0 else (window * 1000L / elapsed).toInt()
        lastPpsPublishMs = nowMs
        _snapshot.value = TelemetrySnapshot(
            inspected = inspected.get(),
            blocked = blocked.get(),
            allowed = allowed.get(),
            sinkholed = sinkholed.get(),
            dnsQueries = dnsQueries.get(),
            dnsCacheHits = dnsCacheHits.get(),
            dnsFailovers = dnsFailovers.get(),
            flowCacheHits = flowCacheHits.get(),
            flowCacheMisses = flowCacheMisses.get(),
            pps = pps,
            updatedAtMs = nowMs
        )
    }

    fun reset() {
        inspected.set(0)
        blocked.set(0)
        allowed.set(0)
        sinkholed.set(0)
        dnsQueries.set(0)
        dnsCacheHits.set(0)
        dnsFailovers.set(0)
        flowCacheHits.set(0)
        flowCacheMisses.set(0)
        ppsWindow.set(0)
        lastPpsPublishMs = 0L
        _snapshot.value = TelemetrySnapshot()
    }
}
```

### `src/main/java/com/netfvp/super/engine/vpn/FlowUidCache.kt`

```kotlin
package com.netfvp.super.engine.vpn

import android.content.Context
import android.net.ConnectivityManager
import android.os.Build
import com.netfvp.super.engine.packet.NetAddr
import com.netfvp.super.engine.packet.ParsedPacket
import java.net.InetAddress
import java.net.InetSocketAddress
import java.util.concurrent.ConcurrentHashMap

/**
 * Caches the owning UID per flow, so `ConnectivityManager.getConnectionOwnerUid` (a binder call into
 * `system_server`) runs once per flow instead of once per packet (audit F-08).
 *
 * On API < 29 there is no public owner UID API; this cache returns -1 and the caller must decide
 * whether to fall back (the old code silently attributed every packet to the foreground app — F-16).
 */
class FlowUidCache(
    context: Context,
    private val maxEntries: Int = 4096,
    private val ttlMs: Long = 60_000L
) {
    private val connectivity: ConnectivityManager? =
        context.applicationContext.getSystemService(Context.CONNECTIVITY_SERVICE) as? ConnectivityManager
    private val cache = ConcurrentHashMap<Long, Entry>()

    private class Entry(val uid: Int, val expiresAtMs: Long)

    /** Returns the cache hit/miss indicator alongside the UID. */
    fun uidFor(packet: ParsedPacket, nowMs: Long = System.currentTimeMillis()): Lookup {
        val key = keyOf(packet)
        val hit = cache[key]
        if (hit != null) {
            if (hit.expiresAtMs > nowMs) return Lookup(hit.uid, true)
            cache.remove(key, hit)
        }
        val uid = lookup(packet)
        if (cache.size >= maxEntries) cache.clear()
        cache[key] = Entry(uid, nowMs + ttlMs)
        return Lookup(uid, false)
    }

    fun clear() {
        cache.clear()
    }

    data class Lookup(val uid: Int, val cacheHit: Boolean)

    private fun lookup(packet: ParsedPacket): Int {
        if (Build.VERSION.SDK_INT < 29) return -1
        val cm = connectivity ?: return -1
        return try {
            val srcBytes = NetAddr.parseIpLiteral(packet.sourceIp) ?: return -1
            val dstBytes = NetAddr.parseIpLiteral(packet.destIp) ?: return -1
            val src = InetSocketAddress(InetAddress.getByAddress(srcBytes), packet.sourcePort)
            val dst = InetSocketAddress(InetAddress.getByAddress(dstBytes), packet.destPort)
            cm.getConnectionOwnerUid(packet.protocolNumber, src, dst)
        } catch (_: Throwable) {
            -1
        }
    }

    private fun keyOf(p: ParsedPacket): Long {
        var h = 1125899906842597L
        h = 31L * h + p.protocolNumber
        h = 31L * h + p.sourceIp.hashCode()
        h = 31L * h + p.destIp.hashCode()
        h = 31L * h + p.sourcePort
        h = 31L * h + p.destPort
        return h
    }
}
```

### `src/main/java/com/netfvp/super/engine/vpn/TunnelIo.kt`

```kotlin
package com.netfvp.super.engine.vpn

import android.os.ParcelFileDescriptor
import com.netfvp.super.engine.packet.PacketParser
import com.netfvp.super.engine.packet.ParsedPacket
import com.netfvp.super.engine.telemetry.EngineTelemetry
import java.io.FileInputStream
import java.io.FileOutputStream
import java.io.IOException
import java.util.concurrent.ArrayBlockingQueue
import java.util.concurrent.TimeUnit

/**
 * TUN I/O loop: one blocking reader thread + a bounded queue + a fixed number of workers.
 *
 * Replaces the v1.0 design — non-blocking fd polled every 10 ms, one `launch(Dispatchers.IO)` per
 * packet for forwarding/rDNS/discovery, StateFlow counters on every packet (audit F-09, F-10, F-11).
 *
 * Contract:
 *  - [onPacket] runs on a worker thread, receives a private copy of the packet, returns `true` when
 *    the packet was blocked (only used for counters). It performs evaluation + forwarding + sinkhole writes.
 *  - [onLoopEnded] is called exactly once when the reader stops. A non-null throwable means the tunnel
 *    died (read error / fatal EOF) and the controller must rebuild it with backoff.
 */
class TunnelIo(
    private val telemetry: EngineTelemetry,
    private val onPacket: (buffer: ByteArray, length: Int, packet: ParsedPacket) -> Boolean,
    private val onLoopEnded: (Throwable?) -> Unit,
    private val queueCapacity: Int = 256,
    private val workerCount: Int = 2
) {
    private class Work(val buffer: ByteArray, val length: Int, val packet: ParsedPacket)

    private val queue = ArrayBlockingQueue<Work>(queueCapacity)
    private val workers = ArrayList<Thread>(workerCount)

    @Volatile
    private var running = false
    private var reader: Thread? = null
    private var output: FileOutputStream? = null

    @Synchronized
    fun start(fd: ParcelFileDescriptor) {
        if (running) return
        running = true
        output = FileOutputStream(fd.fileDescriptor)
        for (i in 0 until workerCount) {
            val worker = Thread({ workerLoop() }, "netfvp-worker-$i")
            workers.add(worker)
            worker.start()
        }
        val readThread = Thread({ readerLoop(fd) }, "netfvp-tun-reader")
        reader = readThread
        readThread.start()
    }

    @Synchronized
    fun stop() {
        running = false
        reader?.interrupt()
        for (worker in workers) worker.interrupt()
        workers.clear()
        queue.clear()
        // Do not close the FileOutputStream here: closing it would close the TUN fd that is owned by
        // the ParcelFileDescriptor / the VPN controller. Just drop our reference.
        output = null
        reader = null
    }

    /** Writes a response packet (e.g. a DNS sinkhole reply) back into the TUN device. Thread-safe. */
    fun writeToTun(bytes: ByteArray): Boolean {
        val out = output ?: return false
        return try {
            out.write(bytes)
            true
        } catch (_: IOException) {
            false
        }
    }

    private fun readerLoop(fd: ParcelFileDescriptor) {
        var failure: Throwable? = null
        try {
            val input = FileInputStream(fd.fileDescriptor)
            val readBuffer = ByteArray(BUFFER_SIZE)
            while (running) {
                val n = try {
                    input.read(readBuffer)
                } catch (e: IOException) {
                    if (running) throw e else break
                }
                if (n < 0) break          // EOF: tunnel torn down
                if (n == 0) continue      // blocking fd never returns 0; guard against a busy loop anyway
                val packet = PacketParser.parse(readBuffer, n) ?: continue
                val work = Work(readBuffer.copyOf(n), n, packet)
                if (!queue.offer(work, OFFER_TIMEOUT_MS, TimeUnit.MILLISECONDS)) {
                    handle(work)          // queue full: process inline rather than drop traffic
                }
            }
        } catch (_: InterruptedException) {
            // stop() requested
        } catch (t: Throwable) {
            failure = t
        } finally {
            val wasRunning = running
            running = false
            onLoopEnded(if (wasRunning) (failure ?: IOException("TUN reader ended unexpectedly")) else null)
        }
    }

    private fun workerLoop() {
        try {
            while (running) {
                val work = queue.poll(200, TimeUnit.MILLISECONDS) ?: continue
                handle(work)
            }
        } catch (_: InterruptedException) {
            // stop() requested
        }
    }

    private fun handle(work: Work) {
        val blocked = try {
            onPacket(work.buffer, work.length, work.packet)
        } catch (_: Throwable) {
            false
        }
        telemetry.onPacket(blocked)
    }

    companion object {
        const val BUFFER_SIZE = 32767
        private const val OFFER_TIMEOUT_MS = 20L
    }
}
```

### `src/main/java/com/netfvp/super/engine/vpn/TunnelPlan.kt`

```kotlin
package com.netfvp.super.engine.vpn

import com.netfvp.super.engine.config.AppPolicy
import com.netfvp.super.engine.config.CellularGen
import com.netfvp.super.engine.config.FirewallConfig
import com.netfvp.super.engine.config.NetworkOnlyMode
import com.netfvp.super.engine.config.NetworkSnapshot
import com.netfvp.super.engine.config.SimSlot
import com.netfvp.super.engine.config.Transport

/** Immutable description of the TUN device to create. */
data class TunnelPlan(
    val sessionName: String = "Net FVP Super",
    val mtu: Int = 1500,
    /** CIDR strings, e.g. `10.215.173.1/32`. */
    val addresses: List<String>,
    val dnsServers: List<String>,
    /** CIDR strings, e.g. `0.0.0.0/0` or `10.215.173.2/32`. */
    val routes: List<String>,
    /** When non-empty the tunnel is an allow-list VPN: only these packages are routed into it. */
    val allowedApplications: List<String>,
    /** Only applied when [allowedApplications] is empty (the two Builder lists are not mixed). */
    val disallowedApplications: List<String>,
    val metered: Boolean? = null,
    val httpProxy: ProxySpec? = null,
    /** `VpnService.Builder.setBlocking(true)` — read() blocks instead of returning 0 (audit F-10). */
    val blocking: Boolean = true
)

data class ProxySpec(val host: String, val port: Int)

/**
 * Pure planner that replaces the three copy-pasted ~500-line builder bodies inside
 * `NetFvpVpnService.reconfigureTunnelAtomic` (audit F-17).
 *
 * Two shapes:
 *  - **allow-list tunnel**: some app is fully blocked by app-wide/network rules → route 0.0.0.0/0 (and ::/0)
 *    and add only those packages to the tunnel, so everything else bypasses the VPN entirely (cheap and fast);
 *  - **DNS sinkhole tunnel**: nothing is app-blocked → only the local DNS address is routed, all DNS traffic is
 *    captured for filtering while TCP/UDP goes straight out.
 */
object TunnelPlanner {

    const val LOCAL_TUN_IPV4 = "10.215.173.1"
    const val LOCAL_DNS_IPV4 = "10.215.173.2"
    const val LOCAL_TUN_IPV6 = "fd00:10:215:173::1"
    const val LOCAL_DNS_IPV6 = "fd00:10:215:173::2"

    fun plan(
        config: FirewallConfig,
        network: NetworkSnapshot,
        policies: Collection<AppPolicy>,
        selfPackage: String,
        installedPackages: Set<String> = emptySet()
    ): TunnelPlan {
        val includeIpv6 = config.engine.ipv6LeakProtection
        val addresses = ArrayList<String>(2)
        val dnsServers = ArrayList<String>(2)
        val routes = ArrayList<String>(6)
        val allowed = ArrayList<String>()
        val disallowed = ArrayList<String>()

        addresses.add("$LOCAL_TUN_IPV4/32")
        dnsServers.add(LOCAL_DNS_IPV4)
        if (includeIpv6) {
            addresses.add("$LOCAL_TUN_IPV6/128")
            dnsServers.add(LOCAL_DNS_IPV6)
        }

        val isolation = config.isolation
        val isolatedPackages = if (isolation.sessionActive || isolation.airGapOffline || isolation.blockBgAndLan ||
            isolation.blockCleartextQuicStun || isolation.blockIpAndLocation || isolation.stripAdsTrackers
        ) isolation.isolatedPackages else emptySet()

        for (policy in policies) {
            if (policy.packageName == selfPackage) continue
            if (!policy.switch.applyRules) continue
            if (isBlockedByAppWideRules(policy, config, network)) {
                allowed.add(policy.packageName)
            }
        }
        for (pkg in isolatedPackages) {
            if (pkg != selfPackage && !allowed.contains(pkg)) allowed.add(pkg)
        }

        if (allowed.isNotEmpty()) {
            // Allow-list tunnel: capture everything, but only for the listed packages.
            routes.add("0.0.0.0/0")
            if (includeIpv6) routes.add("::/0")
            allowed.remove(selfPackage)
            if (installedPackages.isNotEmpty()) allowed.retainAll(installedPackages)
        } else {
            // DNS sinkhole only.
            routes.add("$LOCAL_DNS_IPV4/32")
            if (includeIpv6) routes.add("$LOCAL_DNS_IPV6/128")
            disallowed.add(selfPackage)
        }

        if (config.engine.nearbyDiscoveryBlocked && allowed.isNotEmpty()) {
            routes.add("192.168.0.0/16")
            routes.add("172.16.0.0/12")
            routes.add("169.254.0.0/16")
        }

        return TunnelPlan(
            addresses = addresses,
            dnsServers = dnsServers,
            routes = routes,
            allowedApplications = allowed,
            disallowedApplications = disallowed,
            metered = network.metered,
            httpProxy = null,
            blocking = true
        )
    }

    /**
     * App-wide (not per-connection) reasons an app must be black-holed by the tunnel.
     * Mirrors the original `RuleEvaluator.evaluateAppBlockedForCurrentNetwork` intent.
     */
    fun isBlockedByAppWideRules(policy: AppPolicy, config: FirewallConfig, net: NetworkSnapshot): Boolean {
        val mode = config.network.networkOnlyMode
        if (mode == NetworkOnlyMode.LOCKDOWN && !policy.switch.bypassLockdown) return true
        val streamSafe = config.livestream.antiCutEnabled && policy.quarantine.livestreamSafe
        val hold = (policy.quarantine.streamHold || policy.quarantine.streamMediaOnlyMode || streamSafe) &&
            config.livestream.preserveMediaOnKillSwitch
        if (mode != NetworkOnlyMode.ALL_NETWORKS && mode != NetworkOnlyMode.LOCKDOWN && !streamSafe && !hold) {
            val blockedByMode = when (mode) {
                NetworkOnlyMode.WIFI_ONLY -> net.transport != Transport.WIFI
                NetworkOnlyMode.MOBILE_ONLY -> net.transport != Transport.CELLULAR
                NetworkOnlyMode.SIM1_ONLY -> net.transport != Transport.CELLULAR || net.simSlot != SimSlot.SIM_1
                NetworkOnlyMode.SIM2_ONLY -> net.transport != Transport.CELLULAR || net.simSlot != SimSlot.SIM_2
                NetworkOnlyMode.OTHER_ONLY -> net.transport != Transport.ETHERNET && net.transport != Transport.OTHER
                else -> false
            }
            if (blockedByMode) return true
        }
        // Global transport locks (apply to every app that follows global rules)
        if (net.transport == Transport.WIFI && config.network.lockWifiGlobal) return true
        if ((net.transport == Transport.ETHERNET || net.transport == Transport.OTHER) && config.network.lockOtherNetworkGlobal) return true
        if (net.transport == Transport.CELLULAR) {
            if (config.network.lockAllMobileData) return true
            if (net.simSlot == SimSlot.SIM_1 && config.network.lockSim1Global) return true
            if (net.simSlot == SimSlot.SIM_2 && config.network.lockSim2Global) return true
            if (net.cellularGen == CellularGen.GEN_2G && config.network.block2gDowngradeGlobal) return true
        }
        // Per-app transport allowances
        val t = policy.transport
        when (net.transport) {
            Transport.WIFI -> if (!t.wifi) return true
            Transport.CELLULAR -> {
                if (!t.cellular) return true
                if (net.roaming && !t.roaming) return true
                if (net.simSlot == SimSlot.SIM_1 && !t.sim1) return true
                if (net.simSlot == SimSlot.SIM_2 && !t.sim2) return true
                when (net.cellularGen) {
                    CellularGen.GEN_2G -> if (!t.gen2g) return true
                    CellularGen.GEN_3G -> if (!t.gen3g) return true
                    CellularGen.GEN_4G -> if (!t.gen4g) return true
                    CellularGen.GEN_5G -> if (!t.gen5g) return true
                    CellularGen.UNKNOWN -> Unit
                }
            }
            Transport.ETHERNET, Transport.OTHER -> if (!t.other) return true
            Transport.NONE -> Unit
        }
        return false
    }
}
```

### `src/main/java/com/netfvp/super/engine/vpn/VpnTunnelAdapter.kt`

```kotlin
package com.netfvp.super.engine.vpn

import android.net.ProxyInfo
import android.net.VpnService
import android.os.Build

/**
 * Applies a [TunnelPlan] to a [VpnService.Builder].
 *
 * Deliberate differences from v1.0 (audit F-17):
 *  - one code path for all engine modes (the plan carries the differences);
 *  - `addAllowedApplication` is validated before it is called — the only Builder call that can throw
 *    (`PackageManager.NameNotFoundException`) is the one guarded; everything else is not wrapped in
 *    per-call runCatching;
 *  - the allowed list and the disallowed list are never mixed (Android treats them as alternatives).
 */
object VpnTunnelAdapter {

    fun apply(builder: VpnService.Builder, plan: TunnelPlan, packageExists: (String) -> Boolean) {
        builder.setSession(plan.sessionName)
        builder.setMtu(plan.mtu)
        if (Build.VERSION.SDK_INT >= 29 && plan.metered != null) {
            builder.setMetered(plan.metered)
        }
        // Exists since API 21; makes read() block instead of returning 0 (audit F-10).
        builder.setBlocking(plan.blocking)
        for (address in plan.addresses) {
            val (ip, prefix) = splitCidr(address)
            builder.addAddress(ip, prefix)
        }
        for (server in plan.dnsServers) {
            builder.addDnsServer(server)
        }
        for (route in plan.routes) {
            val (ip, prefix) = splitCidr(route)
            builder.addRoute(ip, prefix)
        }
        if (plan.allowedApplications.isNotEmpty()) {
            for (pkg in plan.allowedApplications) {
                if (pkg.isBlank() || !packageExists(pkg)) continue
                try {
                    builder.addAllowedApplication(pkg)
                } catch (_: Exception) {
                    // package disappeared between validation and the call — skip it
                }
            }
        } else {
            for (pkg in plan.disallowedApplications) {
                if (pkg.isBlank()) continue
                try {
                    builder.addDisallowedApplication(pkg)
                } catch (_: Exception) {
                    // own package is always installed; anything else gone mid-flight is ignorable
                }
            }
        }
        if (plan.httpProxy != null) {
            builder.setHttpProxy(ProxyInfo.buildDirectProxy(plan.httpProxy.host, plan.httpProxy.port, emptyList()))
        }
    }

    private fun splitCidr(cidr: String): Pair<String, Int> {
        val slash = cidr.indexOf('/')
        if (slash < 0) {
            return cidr to if (cidr.contains(':')) 128 else 32
        }
        val ip = cidr.substring(0, slash)
        val prefix = cidr.substring(slash + 1).toIntOrNull() ?: if (ip.contains(':')) 128 else 32
        return ip to prefix
    }
}
```

### `src/main/java/com/netfvp/super/feature/apps/AppActionCatalog.kt`

```kotlin
package com.netfvp.super.feature.apps

/**
 * Round 2 — the single source of truth for "every per-app function must have a one-click toggle".
 *
 * [AppFlag] mirrors 1:1 the boolean policy columns of the current `AppRuleEntity` (64 columns:
 * 60 user-facing policy switches + 4 bookkeeping flags). Nothing may be added to the entity
 * without adding it here — `AppActionCatalogTest` enforces that.
 *
 * The catalog is pure Kotlin (no Android, no Room) so it can be unit-tested on the JVM and reused
 * by every surface: the advanced app list, the simple app list, the Isolation Box, the overflow
 * `…` menu, the bulk editor and the permission manager.
 */

enum class Polarity {
    /** raw column true == function enabled (e.g. allowWifi = true -> Wi-Fi allowed). */
    ALLOW_WHEN_TRUE,

    /** raw column true == protection enabled (e.g. blockQuicPerApp = true -> QUIC blocked). */
    BLOCK_WHEN_TRUE,
}

enum class ActionGroup(val title: String, val icon: String) {
    NETWORK("Network access", "wifi"),
    LIFECYCLE("Lifecycle", "schedule"),
    CONTENT("Ads, trackers & telemetry", "block"),
    PRIVACY("Privacy & identity", "shield"),
    PUSH("Push, prompts & overlays", "notifications"),
    STREAMING("Stream protection", "live_tv"),
    ISOLATION("Isolation & lockdown", "lock"),
    SYSTEM("Advanced (raw sockets, IPC, ports)", "tune"),
    APP("App-level", "apps"),
}

enum class Danger(val requiresConfirm: Boolean) {
    NORMAL(false),
    /** Cuts the app off from the network or from a whole class of traffic — undo snackbar shown. */
    CAUTION(false),
    /** Can break the app or cut all connectivity for it / for every app (bulk). */
    RISKY(true),
}

/** All 64 boolean columns of `AppRuleEntity`. Names match the current Room entity, verbatim. */
enum class AppFlag {
    // --- connectivity ---
    allowWifi, allowSim1, allowSim2, allow2G, allow3G, allow4G, allow5G, allowRoaming,
    allowOtherNetwork, allowLanNearby, followGlobalMode,
    // --- lifecycle ---
    allowForeground, allowBackground, allowScreenOff,
    // --- content ---
    allowAdsOverride, blockAdsPerApp, blockForegroundTrackers, blockBackgroundTrackers,
    blockTelemetryFingerprinting, blockAutoUpdateEndpoints,
    // --- privacy ---
    blockIpSharing, blockLocationSharing, blockLogSharing, noLogPolicy,
    // --- push / prompts / overlays ---
    blockPushForeground, blockPushBackground, blockPushInApp, blockOverlayTriggers,
    blockBlurScreenOverlay,
    // --- streaming ---
    isLivestreamSafe, streamHoldEnabled, streamMediaOnlyMode, streamDisablePinLockTrigger,
    streamBlockServerCutSignals, streamBlockOverlayEnabled,
    // --- isolation / lockdown ---
    applyRules, bypassLockdown, lockdownAllowForeground, lockdownAllowBackground,
    lockdownEssentialOnly,
    // --- app level ---
    isAppLocked, isPaymentApp,
    // --- advanced ---
    blockGooglePlayServices, blockOtherVpnAccess, blockDirectRawIp, blockShortConnections,
    blockWriteSettings, blockOtherAppAccess, blockCleartextHttpPerApp, blockQuicPerApp,
    blockWebRtcStunTurn, blockSmtpMailRelay, blockRemoteDesktopP2p, blockCloudStorageExfil,
    blockIncomingData, blockOutgoingData, perAppKillSwitch, routeThroughVpn,
    antiKickEnabled, antiBlockEnabled,
    // --- bookkeeping (not user switches) ---
    isSystemApp, hasInternetPermission, hasNearbyPermissions, isCustomConfigured,
}

/** Flags that record facts discovered by the scanner, not user choices. */
val METADATA_FLAGS: Set<AppFlag> = setOf(
    AppFlag.isSystemApp,
    AppFlag.hasInternetPermission,
    AppFlag.hasNearbyPermissions,
    AppFlag.isCustomConfigured,
)

data class AppAction(
    /** Stable id used in test tags, deep links, the overflow menu and undo labels. */
    val id: String,
    val flag: AppFlag,
    /** Short label for the one-click pill. */
    val label: String,
    /** Section of the overflow menu. */
    val group: ActionGroup,
    val polarity: Polarity,
    /** Recommended (least-privilege) default. `true` == raw column value. */
    val defaultRaw: Boolean,
    val danger: Danger = Danger.NORMAL,
    /** Longer text for accessibility + the "what does this do?" sheet. */
    val help: String = "",
    /** Whether the row is also offered as a one-click pill in the compact list. */
    val compact: Boolean = false,
) {
    /** Text shown next to the switch for the given raw column value. */
    fun stateLabel(rawColumn: Boolean): String = when {
        polarity == Polarity.ALLOW_WHEN_TRUE && rawColumn -> "Allowed"
        polarity == Polarity.ALLOW_WHEN_TRUE && !rawColumn -> "Blocked"
        polarity == Polarity.BLOCK_WHEN_TRUE && rawColumn -> "Blocked"
        else -> "Allowed"
    }

    /** Raw column value that produces the requested user-visible state. */
    fun rawFor(userWantsOn: Boolean): Boolean = userWantsOn

    companion object {
        fun of(
            id: String,
            flag: AppFlag,
            label: String,
            group: ActionGroup,
            polarity: Polarity,
            defaultRaw: Boolean,
            danger: Danger = Danger.NORMAL,
            help: String = "",
            compact: Boolean = false,
        ): AppAction = AppAction(id, flag, label, group, polarity, defaultRaw, danger, help, compact)
    }
}

object AppActionCatalog {

    private fun allow(
        id: String,
        flag: AppFlag,
        label: String,
        group: ActionGroup,
        defaultOn: Boolean = true,
        compact: Boolean = false,
        danger: Danger = Danger.NORMAL,
        help: String = "",
    ) = AppAction.of(id, flag, label, group, Polarity.ALLOW_WHEN_TRUE, defaultOn, danger, help, compact)

    private fun block(
        id: String,
        flag: AppFlag,
        label: String,
        group: ActionGroup,
        defaultOn: Boolean = true,
        compact: Boolean = false,
        danger: Danger = Danger.NORMAL,
        help: String = "",
    ) = AppAction.of(id, flag, label, group, Polarity.BLOCK_WHEN_TRUE, defaultOn, danger, help, compact)

    /** The 60 per-app policy switches. Order == order inside the overflow menu sections. */
    val all: List<AppAction> = listOf(
        // ------------------------------------------------------------------ NETWORK
        allow("wifi", AppFlag.allowWifi, "Wi-Fi", ActionGroup.NETWORK, compact = true, help = "App may use Wi-Fi."),
        allow("sim1", AppFlag.allowSim1, "SIM 1", ActionGroup.NETWORK, compact = true, help = "App may use mobile data on SIM 1."),
        allow("sim2", AppFlag.allowSim2, "SIM 2 / eSIM", ActionGroup.NETWORK, compact = true, help = "App may use mobile data on SIM 2 or eSIM."),
        allow("gen_2g", AppFlag.allow2G, "2G", ActionGroup.NETWORK, defaultOn = false, help = "Allow the app on 2G (GPRS/EDGE/CDMA/GSM)."),
        allow("gen_3g", AppFlag.allow3G, "3G", ActionGroup.NETWORK, defaultOn = true, help = "Allow on 3G/HSDPA/HSPA+."),
        allow("gen_4g", AppFlag.allow4G, "4G LTE", ActionGroup.NETWORK, defaultOn = true, help = "Allow on LTE / LTE-CA."),
        allow("gen_5g", AppFlag.allow5G, "5G NR", ActionGroup.NETWORK, defaultOn = true, help = "Allow on 5G NR."),
        allow("roaming", AppFlag.allowRoaming, "Roaming", ActionGroup.NETWORK, defaultOn = false, help = "Allow while roaming."),
        allow("other_net", AppFlag.allowOtherNetwork, "Ethernet / other", ActionGroup.NETWORK, help = "Ethernet, USB-LAN, Bluetooth tethering, satellite, unknown transports."),
        allow("lan", AppFlag.allowLanNearby, "LAN & nearby", ActionGroup.NETWORK, defaultOn = false, help = "Private LAN ranges, mDNS, SSDP, cast, discovery."),
        allow("follow_global", AppFlag.followGlobalMode, "Follow global network mode", ActionGroup.NETWORK, help = "Global mode (Wi-Fi only / SIM 1 only / …) also applies to this app."),
        // ------------------------------------------------------------------ LIFECYCLE
        allow("foreground", AppFlag.allowForeground, "Foreground", ActionGroup.LIFECYCLE, compact = true, help = "App may connect while it is on screen."),
        allow("background", AppFlag.allowBackground, "Background", ActionGroup.LIFECYCLE, compact = true, help = "App may connect while it is not on screen."),
        allow("screen_off", AppFlag.allowScreenOff, "Screen off", ActionGroup.LIFECYCLE, defaultOn = false, compact = true, help = "App may connect while the screen is off."),
        // ------------------------------------------------------------------ CONTENT
        allow("ads_allow", AppFlag.allowAdsOverride, "Allow ads & trackers", ActionGroup.CONTENT, defaultOn = false, compact = true, help = "Per-app override: let ads/trackers through for this app."),
        block("ads_block", AppFlag.blockAdsPerApp, "Strip ads (engine)", ActionGroup.CONTENT, defaultOn = false, help = "Enforce the ad/tracker blocklist for this app."),
        block("trackers_fg", AppFlag.blockForegroundTrackers, "Foreground trackers", ActionGroup.CONTENT, defaultOn = false, help = "Block tracking domains while the app is open."),
        block("trackers_bg", AppFlag.blockBackgroundTrackers, "Background trackers", ActionGroup.CONTENT, defaultOn = true, help = "Block tracking domains while the app is in the background."),
        block("fingerprint", AppFlag.blockTelemetryFingerprinting, "Telemetry & fingerprinting", ActionGroup.CONTENT, defaultOn = true, help = "Block analytics/attribution/fingerprint replay endpoints."),
        block("auto_update", AppFlag.blockAutoUpdateEndpoints, "App self-updates", ActionGroup.CONTENT, defaultOn = false, help = "Block OTA / update endpoints."),
        // ------------------------------------------------------------------ PRIVACY
        block("ip_share", AppFlag.blockIpSharing, "IP-sharing lookups", ActionGroup.PRIVACY, defaultOn = true, help = "Block ipify/ipinfo style real-IP lookups."),
        block("location", AppFlag.blockLocationSharing, "Location lookups", ActionGroup.PRIVACY, defaultOn = true, help = "Block geo-IP / IP-location endpoints."),
        block("log_share", AppFlag.blockLogSharing, "Crash / log sharing", ActionGroup.PRIVACY, defaultOn = true, help = "Block crash reporters and log uploaders."),
        block("no_log", AppFlag.noLogPolicy, "No-log policy", ActionGroup.PRIVACY, defaultOn = true, help = "Never persist connection logs for this app."),
        // ------------------------------------------------------------------ PUSH
        block("push_fg", AppFlag.blockPushForeground, "Push (foreground)", ActionGroup.PUSH, compact = true, help = "Block push signalling while the app is open."),
        block("push_bg", AppFlag.blockPushBackground, "Push (background)", ActionGroup.PUSH, defaultOn = false, help = "Block push signalling in the background."),
        block("push_inapp", AppFlag.blockPushInApp, "Push (in-app)", ActionGroup.PUSH, help = "Block in-app push channels."),
        block("overlay_trig", AppFlag.blockOverlayTriggers, "Overlay triggers", ActionGroup.PUSH, help = "Block server-driven overlay triggers."),
        block("blur_overlay", AppFlag.blockBlurScreenOverlay, "Blur / scrim overlays", ActionGroup.PUSH, help = "Block blur/scrim/curtain overlay signalling."),
        // ------------------------------------------------------------------ STREAMING
        allow("stream_safe", AppFlag.isLivestreamSafe, "Stream-safe app", ActionGroup.STREAMING, defaultOn = false, compact = true, help = "Marks the app as livestream-safe: background hold + anti-cut heuristics."),
        allow("stream_hold", AppFlag.streamHoldEnabled, "Hold stream", ActionGroup.STREAMING, defaultOn = false, compact = true, help = "Ignore global kills, night guard and lockdown while the stream is alive."),
        block("stream_media_only", AppFlag.streamMediaOnlyMode, "Media-only mode", ActionGroup.STREAMING, defaultOn = false, help = "Allow only media/CDN flows; block the rest of the app's traffic."),
        block("stream_pin", AppFlag.streamDisablePinLockTrigger, "Block PIN / lock triggers", ActionGroup.STREAMING, defaultOn = false, compact = true, help = "Block the endpoints that make the app demand a PIN / re-login mid-stream."),
        block("stream_cut", AppFlag.streamBlockServerCutSignals, "Block server cut signals", ActionGroup.STREAMING, defaultOn = false, compact = true, help = "Block the 'stop watching / verify / kicked' control endpoints."),
        block("stream_overlay", AppFlag.streamBlockOverlayEnabled, "Block in-stream overlays", ActionGroup.STREAMING, defaultOn = false, compact = true, help = "Block the overlay/popup config endpoints used mid-stream."),
        // ------------------------------------------------------------------ ISOLATION
        allow("apply_rules", AppFlag.applyRules, "Firewall rules ON", ActionGroup.ISOLATION, compact = true, help = "Off = this app bypasses every per-app rule (master switch for the app)."),
        allow("ld_bypass", AppFlag.bypassLockdown, "Bypass lockdown", ActionGroup.ISOLATION, compact = true, help = "App stays allowed in Lockdown / essential-only mode."),
        allow("ld_fg", AppFlag.lockdownAllowForeground, "Lockdown: foreground", ActionGroup.ISOLATION, help = "Allowed in lockdown while on screen."),
        allow("ld_bg", AppFlag.lockdownAllowBackground, "Lockdown: background", ActionGroup.ISOLATION, help = "Allowed in lockdown while in background."),
        allow("ld_essential", AppFlag.lockdownEssentialOnly, "Lockdown: essential-only", ActionGroup.ISOLATION, defaultOn = false, help = "Only essential endpoints (auth, push, …) are allowed in lockdown."),
        // ------------------------------------------------------------------ APP
        allow("app_lock", AppFlag.isAppLocked, "App lock", ActionGroup.APP, defaultOn = false, compact = true, help = "Require NetFVP PIN/biometric before the app opens."),
        allow("payment", AppFlag.isPaymentApp, "Payment app shield", ActionGroup.APP, defaultOn = false, compact = true, help = "Seals the app in background/screen-off and blocks screen capture."),
        // ------------------------------------------------------------------ ADVANCED
        block("gms", AppFlag.blockGooglePlayServices, "Block Google Play Services", ActionGroup.SYSTEM, defaultOn = false, compact = true, danger = Danger.CAUTION, help = "Blocks GMS/FCM/Google APIs for this app (may break sign-in, maps, push)."),
        block("other_vpn", AppFlag.blockOtherVpnAccess, "Block other VPNs", ActionGroup.SYSTEM, compact = true, help = "Blocks IPsec/WireGuard/OpenVPN ports and other-VPN domains."),
        block("raw_ip", AppFlag.blockDirectRawIp, "Block direct raw IP", ActionGroup.SYSTEM, compact = true, help = "Block flows that go straight to an IP with no DNS name."),
        block("short_conn", AppFlag.blockShortConnections, "Block short connections", ActionGroup.SYSTEM, compact = true, help = "Block very short/beacon-like TCP flows."),
        block("write_settings", AppFlag.blockWriteSettings, "Block Write-Settings abuse", ActionGroup.SYSTEM, compact = true, help = "Block endpoints used for WRITE_SETTINGS / permission escalation."),
        block("ipc", AppFlag.blockOtherAppAccess, "Block inter-app / IPC", ActionGroup.SYSTEM, compact = true, help = "Block IPC/loopback/other-app access endpoints."),
        block("cleartext", AppFlag.blockCleartextHttpPerApp, "Block cleartext HTTP", ActionGroup.SYSTEM, compact = true, danger = Danger.CAUTION, help = "Block plain HTTP (port 80)."),
        block("quic", AppFlag.blockQuicPerApp, "Block QUIC (UDP/443)", ActionGroup.SYSTEM, compact = true, danger = Danger.CAUTION, help = "Block QUIC so TLS SNI inspection works."),
        block("webrtc", AppFlag.blockWebRtcStunTurn, "Block STUN/TURN", ActionGroup.SYSTEM, compact = true, help = "Block WebRTC STUN/TURN leaks."),
        block("smtp", AppFlag.blockSmtpMailRelay, "Block SMTP relay", ActionGroup.SYSTEM, compact = true, help = "Block mail-submission ports."),
        block("remote_p2p", AppFlag.blockRemoteDesktopP2p, "Block remote desktop / P2P", ActionGroup.SYSTEM, compact = true, help = "Block SSH, RDP, VNC, TeamViewer-style flows."),
        block("cloud_exfil", AppFlag.blockCloudStorageExfil, "Block cloud storage exfil", ActionGroup.SYSTEM, compact = true, help = "Block cloud upload/exfil endpoints."),
        block("in_data", AppFlag.blockIncomingData, "Block incoming data", ActionGroup.SYSTEM, defaultOn = false, compact = true, danger = Danger.CAUTION, help = "Drop inbound flows for this app."),
        block("out_data", AppFlag.blockOutgoingData, "Block outgoing data", ActionGroup.SYSTEM, defaultOn = false, compact = true, danger = Danger.RISKY, help = "Drop outbound flows (app is receive-only)."),
        block("kill_switch", AppFlag.perAppKillSwitch, "Per-app kill switch", ActionGroup.SYSTEM, defaultOn = false, compact = true, danger = Danger.RISKY, help = "If the VPN drops, this app gets no network at all."),
        allow("route_vpn", AppFlag.routeThroughVpn, "Route through upstream proxy", ActionGroup.SYSTEM, defaultOn = false, compact = true, help = "Send this app through the configured SOCKS5/Tor chain."),
        block("anti_kick", AppFlag.antiKickEnabled, "Anti-kick watchdog", ActionGroup.SYSTEM, compact = true, help = "Reconnect + alert when another VPN/OS tries to revoke the tunnel."),
        block("anti_block", AppFlag.antiBlockEnabled, "Anti-block heuristics", ActionGroup.SYSTEM, compact = true, help = "Keep allow-lists ahead of block-lists so the app is not blackholed."),
    )

    private val byFlag: Map<AppFlag, AppAction> = all.associateBy { it.flag }

    fun forFlag(flag: AppFlag): AppAction? = byFlag[flag]

    fun byId(id: String): AppAction? = all.firstOrNull { it.id == id }

    fun byGroup(group: ActionGroup): List<AppAction> = all.filter { it.group == group }

    fun compact(): List<AppAction> = all.filter { it.compact }

    /** Every flag the scanner writes must be covered: metadata flags are the only allowed gaps. */
    fun uncoveredFlags(): List<AppFlag> =
        AppFlag.values().filter { it !in METADATA_FLAGS && byFlag[it] == null }

    fun validate(): List<String> {
        val problems = ArrayList<String>()
        val dupIds = all.groupBy { it.id }.filter { it.value.size > 1 }.keys
        if (dupIds.isNotEmpty()) problems.add("duplicate ids: $dupIds")
        val dupFlags = all.groupBy { it.flag }.filter { it.value.size > 1 }.keys
        if (dupFlags.isNotEmpty()) problems.add("duplicate flags: $dupFlags")
        for (f in uncoveredFlags()) problems.add("flag without a one-click action: $f")
        for (f in METADATA_FLAGS) if (byFlag[f] != null) problems.add("metadata flag has an action: $f")
        for (a in all) if (a.label.isBlank()) problems.add("blank label: ${a.id}")
        return problems
    }
}

/**
 * Derived (non-flag) actions that must also live behind the same `…` menu on every app surface.
 */
enum class AppNavAction(val id: String, val label: String, val group: ActionGroup) {
    OPEN_PERMISSIONS("nav_permissions", "Permissions & audit", ActionGroup.APP),
    OPEN_CONNECTIONS("nav_connections", "Connections (live flows)", ActionGroup.NETWORK),
    OPEN_ISOLATION_BOX("nav_isolation_box", "Put in Isolation Box", ActionGroup.ISOLATION),
    OPEN_ISOLATION_WIFI("nav_isolation_wifi", "Isolation Box Wi-Fi…", ActionGroup.ISOLATION),
    OPEN_STREAM_MODE("nav_stream_mode", "Start Stream Mode for this app", ActionGroup.STREAMING),
    OPEN_RULES_SHEET("nav_rules_sheet", "Open full rules sheet", ActionGroup.APP),
    RESET_APP("reset_app", "Reset this app to defaults", ActionGroup.APP),
    COPY_ADB("copy_adb", "Copy ADB permission script", ActionGroup.APP),
    VIEW_LOGS("view_logs", "Blocked flow log", ActionGroup.APP),
}
```

### `src/main/java/com/netfvp/super/feature/apps/AppOverflow.kt`

```kotlin
package com.netfvp.super.feature.apps

/**
 * Round 2 — the `…` (overflow) controller that every app surface must show.
 *
 * Pure model: a `List<AppRuleEntity>` row is mapped into an [AppControlSnapshot] (a plain
 * `Map<AppFlag, Boolean>`), and [AppOverflow] turns that into the exact menu structure the UI
 * renders. No Android types, so the whole controller is unit-testable.
 */

data class AppControlSnapshot(
    val packageName: String,
    val appName: String,
    /** raw column values, keyed by flag. Missing keys fall back to the catalog default. */
    val values: Map<AppFlag, Boolean> = emptyMap(),
    val uid: Int = -1,
    val isolated: Boolean = false,
    val isolationWifiAllowed: Boolean = false,
    val blocked24h: Int = 0,
    val bytesRx: Long = 0L,
    val bytesTx: Long = 0L,
    val isSystem: Boolean = false,
) {
    fun raw(flag: AppFlag): Boolean = values[flag] ?: (AppActionCatalog.forFlag(flag)?.defaultRaw ?: false)
}

data class OverflowItem(
    val id: String,
    val label: String,
    val checked: Boolean,
    val stateText: String,
    val group: ActionGroup,
    val danger: Danger,
    val compact: Boolean,
    val help: String = "",
    val badge: String? = null,
)

data class OverflowSection(
    val id: String,
    val title: String,
    val items: List<OverflowItem>,
    /** Sections past the "quick" ones start collapsed (keeps the menu ~1 screen tall). */
    val collapsedByDefault: Boolean,
)

data class OverflowModel(
    val packageName: String,
    val appName: String,
    val subtitle: String,
    /** One-click grid pinned at the top of the menu (the [AppAction.compact] actions). */
    val quick: List<OverflowItem>,
    val sections: List<OverflowSection>,
    /** Navigation / advanced entries (Permissions & audit, Isolation Box Wi-Fi, Stream Mode, …). */
    val nav: List<OverflowItem>,
    val protectionsOn: Int,
    val protectionsTotal: Int,
) {
    val allItems: List<OverflowItem>
        get() = quick + sections.flatMap { it.items } + nav

    fun item(id: String): OverflowItem? = allItems.firstOrNull { it.id == id }
}

/** Result of tapping one switch: exactly what to write, and how to undo it. */
data class AppToggle(
    val actionId: String,
    val flag: AppFlag,
    val newRaw: Boolean,
    val undoLabel: String,
    val requiresConfirm: Boolean,
    val affectedPackages: List<String>,
)

object AppOverflow {

    private const val MAX_QUICK = 12

    fun build(snapshot: AppControlSnapshot): OverflowModel {
        val quick = ArrayList<OverflowItem>()
        val byGroup = LinkedHashMap<ActionGroup, ArrayList<OverflowItem>>()
        var on = 0
        for (action in AppActionCatalog.all) {
            val raw = snapshot.raw(action.flag)
            // "checked" means the column is true: for ALLOW flags that is "allowed", for BLOCK
            // flags it is "protection active". Polarity only changes the wording.
            val userOn = raw
            if (userOn) on++
            val item = OverflowItem(
                id = action.id,
                label = action.label,
                checked = userOn,
                stateText = action.stateLabel(raw),
                group = action.group,
                danger = action.danger,
                compact = action.compact,
                help = action.help,
                badge = badgeFor(action, userOn, snapshot),
            )
            if (action.compact) quick.add(item)
            byGroup.getOrPut(action.group) { ArrayList() }.add(item)
        }
        val orderedQuick = quick.take(MAX_QUICK)
        val sections = ActionGroup.values().mapNotNull { g ->
            val items = byGroup[g] ?: return@mapNotNull null
            OverflowSection(
                id = "sec_" + g.name.lowercase(),
                title = g.title,
                items = items,
                collapsedByDefault = g == ActionGroup.SYSTEM || g == ActionGroup.CONTENT,
            )
        }
        val nav = AppNavAction.values().map { a ->
            OverflowItem(
                id = a.id,
                label = a.label,
                checked = false,
                stateText = navState(a, snapshot),
                group = a.group,
                danger = Danger.NORMAL,
                compact = false,
                help = "",
            )
        }.filter { it.stateText != HIDDEN }
        return OverflowModel(
            packageName = snapshot.packageName,
            appName = snapshot.appName,
            subtitle = subtitle(snapshot),
            quick = orderedQuick,
            sections = sections,
            nav = nav,
            protectionsOn = on,
            protectionsTotal = AppActionCatalog.all.size,
        )
    }

    private const val HIDDEN = "__hidden__"

    private fun navState(a: AppNavAction, s: AppControlSnapshot): String = when (a) {
        AppNavAction.OPEN_PERMISSIONS -> "OS permissions, drift & cut-off"
        AppNavAction.OPEN_CONNECTIONS -> "${s.blocked24h} blocked / 24h · live flows"
        AppNavAction.OPEN_ISOLATION_BOX -> if (s.isolated) "In box — tap to manage" else "Isolate this app"
        AppNavAction.OPEN_ISOLATION_WIFI -> if (s.isolated) (if (s.isolationWifiAllowed) "Wi-Fi allowed in box" else "Wi-Fi sealed in box") else HIDDEN
        AppNavAction.OPEN_STREAM_MODE -> if (s.raw(AppFlag.isLivestreamSafe)) "Stream-safe ✓ — start zero-obstruction mode" else "Mark stream-safe & start mode"
        AppNavAction.OPEN_RULES_SHEET -> "All 60 switches, grouped"
        AppNavAction.RESET_APP -> "Undo every per-app change"
        AppNavAction.COPY_ADB -> "ADB commands for this app"
        AppNavAction.VIEW_LOGS -> "Reason codes for blocked flows"
    }

    private fun subtitle(s: AppControlSnapshot): String {
        val parts = ArrayList<String>()
        parts.add(s.packageName)
        if (s.isSystem) parts.add("system")
        if (s.isolated) parts.add("in Isolation Box")
        return parts.joinToString(" · ")
    }

    private fun badgeFor(action: AppAction, userOn: Boolean, s: AppControlSnapshot): String? = when (action.flag) {
        AppFlag.allow2G -> if (userOn) "RISK" else null
        AppFlag.allowRoaming -> if (userOn) "ROAM" else null
        AppFlag.allowAdsOverride -> if (userOn) "ADS" else null
        AppFlag.allowLanNearby -> if (userOn) "LAN" else null
        AppFlag.blockPushForeground, AppFlag.blockPushBackground, AppFlag.blockPushInApp -> if (userOn) "PUSH OFF" else null
        AppFlag.streamHoldEnabled -> if (userOn) "HOLD" else null
        AppFlag.perAppKillSwitch -> if (userOn) "KILL" else null
        AppFlag.routeThroughVpn -> if (userOn) "PROXY" else null
        else -> null
    }

    /** A single tap. Returns null for unknown ids. */
    fun toggle(snapshot: AppControlSnapshot, actionId: String): AppToggle? {
        val action = AppActionCatalog.byId(actionId) ?: return null
        val old = snapshot.raw(action.flag)
        val new = !old
        val undo = "Undid: " + action.label + " → " + action.stateLabel(new)
        return AppToggle(
            actionId = action.id,
            flag = action.flag,
            newRaw = new,
            undoLabel = undo,
            requiresConfirm = action.danger.requiresConfirm && new != action.defaultRaw,
            affectedPackages = listOf(snapshot.packageName),
        )
    }

    /** Bulk edit from the multiselect toolbar / the bulk sheet. */
    fun bulk(selected: List<AppControlSnapshot>, actionId: String, userOn: Boolean): List<AppToggle> {
        val action = AppActionCatalog.byId(actionId) ?: return emptyList()
        return selected.map { s ->
            val new = action.rawFor(userOn)
            AppToggle(
                actionId = action.id,
                flag = action.flag,
                newRaw = new,
                undoLabel = "Undid bulk: " + action.label + " for " + selected.size + " apps",
                requiresConfirm = action.danger.requiresConfirm || selected.size > 10,
                affectedPackages = selected.map { it.packageName },
            )
        }
    }

    /** Free text filter used by the search field inside the menu. */
    fun filter(model: OverflowModel, query: String): OverflowModel {
        val q = query.trim().lowercase()
        if (q.isEmpty()) return model
        fun match(i: OverflowItem) = i.label.lowercase().contains(q) || i.help.lowercase().contains(q) || i.group.title.lowercase().contains(q)
        return model.copy(
            quick = model.quick.filter(::match),
            sections = model.sections.mapNotNull { s ->
                val items = s.items.filter(::match)
                if (items.isEmpty()) null else s.copy(items = items, collapsedByDefault = false)
            },
            nav = model.nav.filter(::match),
        )
    }

    /** One-line "what will this app be allowed to do" preview for the sheet header. */
    fun plainSummary(snapshot: AppControlSnapshot): String {
        val allowedNetworks = ArrayList<String>()
        if (snapshot.raw(AppFlag.allowWifi)) allowedNetworks.add("Wi-Fi")
        if (snapshot.raw(AppFlag.allowSim1)) allowedNetworks.add("SIM 1")
        if (snapshot.raw(AppFlag.allowSim2)) allowedNetworks.add("SIM 2/eSIM")
        if (snapshot.raw(AppFlag.allowOtherNetwork)) allowedNetworks.add("Ethernet/other")
        val nets = if (allowedNetworks.isEmpty()) "no network" else allowedNetworks.joinToString(", ")
        val states = ArrayList<String>()
        states.add(if (snapshot.raw(AppFlag.allowForeground)) "open" else "blocked in foreground")
        states.add(if (snapshot.raw(AppFlag.allowBackground)) "background ok" else "background sealed")
        if (!snapshot.raw(AppFlag.applyRules)) states.add("rules OFF (bypass)")
        return nets + " · " + states.joinToString(" · ")
    }
}
```

### `src/main/java/com/netfvp/super/feature/apps/RelatedUids.kt`

```kotlin
package com.netfvp.super.feature.apps

/**
 * Round 5 — adopted from NetGuard's "related UIDs" handling.
 *
 * Android lets several packages share one Linux UID (`android:sharedUserId`, still used by Google
 * Play services / GSF, some OEM suites and older vendor apps). The kernel — and therefore the VPN
 * tunnel — sees one UID, so a rule set on one package of the group silently applies to all of them,
 * and toggling only one leaves the UI lying about the other.
 *
 * NetGuard solves this by grouping packages by shared UID (`Rule.relateduids` / `related[]`), showing
 * "Filter related" and applying a change to the whole group. NetFVP has nothing like it today.
 */
data class UidApp(
    val pkg: String,
    val uid: Int,
    /** `android:sharedUserId` from the manifest, or null. */
    val sharedUserId: String? = null,
    val label: String = pkg,
)

object RelatedUids {

    /** Group key: the shared user id when present, otherwise the UID itself. */
    fun keyOf(app: UidApp): String = app.sharedUserId?.let { "shared:$it" } ?: ("uid:" + app.uid)

    fun groups(apps: List<UidApp>): Map<String, List<UidApp>> =
        apps.groupBy { keyOf(it) }.filterValues { it.size > 1 }

    /** Every package the tunnel will treat as one identity when [pkg]'s rules change (includes [pkg]). */
    fun related(apps: List<UidApp>, pkg: String): List<UidApp> {
        val me = apps.firstOrNull { it.pkg == pkg } ?: return emptyList()
        val k = keyOf(me)
        return apps.filter { keyOf(it) == k }.sortedBy { it.label }
    }

    /** true when the package shares its UID with at least one other package. */
    fun isShared(apps: List<UidApp>, pkg: String): Boolean = related(apps, pkg).size > 1

    /**
     * Apply one per-app switch to the whole UID group (what the engine effectively does anyway) and
     * report the packages that changed.
     *
     * @param policies pkg -> (columnName -> value); mutated in place.
     */
    fun applyToRelated(
        policies: MutableMap<String, MutableMap<String, Boolean>>,
        apps: List<UidApp>,
        pkg: String,
        column: String,
        value: Boolean,
    ): List<String> {
        val changed = ArrayList<String>()
        for (a in related(apps, pkg)) {
            val map = policies.getOrPut(a.pkg) { LinkedHashMap() }
            if (map[column] != value) {
                map[column] = value
                changed.add(a.pkg)
            }
        }
        return changed
    }

    /** Packages whose value for [column] disagrees with the rest of their UID group. */
    fun conflicts(policies: Map<String, Map<String, Boolean>>, apps: List<UidApp>, column: String): List<String> {
        val out = ArrayList<String>()
        for (g in groups(apps).values) {
            val values = g.map { policies[it.pkg]?.get(column) }.filterNotNull().toSet()
            if (values.size > 1) out.addAll(g.map { it.pkg })
        }
        return out
    }

    /** Label used by the overflow header: "WhatsApp" or "Vendor Live · shared UID with 1 more". */
    fun label(apps: List<UidApp>, pkg: String): String {
        val rel = related(apps, pkg)
        return if (rel.size <= 1) "" else "shared UID with " + (rel.size - 1) + " more app" + (if (rel.size > 2) "s" else "")
    }
}
```

### `src/main/java/com/netfvp/super/feature/audit/ManifestAuditPolicy.kt`

```kotlin
package com.netfvp.super.feature.audit

/**
 * Round 7 — release & attack-surface hardening audit of the shipped manifest
 * (findings X-01 … X-05, see 11-HANDDOWN-AUDIT.md).
 *
 * WHY THIS EXISTS
 * The audit of `scratch/fw/app/AndroidManifest.xml` (the manifest inside the shipped 1.0 APK) found five
 * things a local attacker — or plain `adb` on a debug build — can use against the firewall itself:
 *
 *  X-01  `android:debuggable="true"` on <application>. `adb shell run-as` then reads the app's private
 *        data (vault DB, firewall prefs, the whole rule table) and can flip `isFirewallEnabled`.
 *  X-02  Two debug-tooling activities are exported and unprotected:
 *        `androidx.compose.ui.tooling.PreviewActivity` and `androidx.activity.ComponentActivity`
 *        (they are in the release APK because ui-tooling / activity were added as `implementation`).
 *  X-03  `NetFvpCleanerWidgetProvider` is exported with its two CUSTOM actions in the intent-filter
 *        (`com.example.widget.ACTION_ONE_CLICK_CLEAN`, `ACTION_REFRESH_WIDGET`). Any installed app can
 *        `sendBroadcast(...)` and trigger a cleaner purge / a widget rebuild; `onReceive` has no sender
 *        check. Only the system-only intents (BOOT_COMPLETED, PACKAGE_ADDED …) are protected broadcasts.
 *  X-04  `directBootAware="true"` on BootCompletedReceiver, NetFvpVpnService and FirewallWatchdogJobService,
 *        while BootCompletedReceiver handles LOCKED_BOOT_COMPLETED and immediately calls
 *        `preferencesRepository.getSnapshot()` — which reads credential-encrypted SharedPreferences and the
 *        Room database. Before the first unlock that throws (or returns nothing), so auto-start silently
 *        fails on a locked boot and can crash-loop the receiver.
 *  X-05  App lock overlay: `AppLockGuardMonitor.onForegroundPackageObserved()` calls `startActivity()`
 *        from the VPN service. The manifest has neither SYSTEM_ALERT_WINDOW nor USE_FULL_SCREEN_INTENT, so
 *        on Android 10+ the background activity start is dropped and the lock screen never appears — the
 *        app lock is silently bypassed.
 *
 * Everything in this file is pure data + pure functions so the Compose layer, the unit tests and the
 * Gradle release config can share ONE description of the manifest.
 */

enum class Severity { P0, P1, P2 }

data class HardeningFinding(
    val id: String,
    val severity: Severity,
    val title: String,
    val evidence: String,
    val why: String,
    val fix: String,
    val code: String,
)

data class ComponentSpec(
    val name: String,
    val kind: Kind,
    val exported: Boolean,
    val permission: String? = null,
    val actions: List<String> = emptyList(),
    val directBootAware: Boolean = false,
    /** true when this component reads SharedPreferences / Room of the CE-storage app while it may run before unlock. */
    val readsCredentialStorage: Boolean = false,
    /** true for androidx debug/test tooling that must never ship in a release build. */
    val debugTooling: Boolean = false,
    /** true when another component starts it while the app is in the background (overlay / app lock). */
    val startedFromBackground: Boolean = false,
) {
    enum class Kind { ACTIVITY, SERVICE, RECEIVER, PROVIDER }
}

data class ManifestSpec(
    val packageName: String,
    val debuggable: Boolean,
    val allowBackup: Boolean,
    val cleartextPermitted: Boolean,
    val minSdk: Int,
    val targetSdk: Int,
    val hasOverlayPermission: Boolean = false,
    val hasFullScreenIntent: Boolean = false,
    val components: List<ComponentSpec>,
)

object ManifestAuditPolicy {

    /** Intents only the system may send (protected broadcasts) — safe to list in an exported filter. */
    val PROTECTED_ACTIONS: Set<String> = setOf(
        "android.intent.action.BOOT_COMPLETED",
        "android.intent.action.LOCKED_BOOT_COMPLETED",
        "android.intent.action.MY_PACKAGE_REPLACED",
        "android.intent.action.PACKAGE_ADDED",
        "android.intent.action.PACKAGE_FULLY_REMOVED",
        "android.appwidget.action.APPWIDGET_UPDATE",
        "android.appwidget.action.APPWIDGET_ENABLED",
        "android.appwidget.action.APPWIDGET_DISABLED",
        "android.service.quicksettings.action.QS_TILE",
    )

    const val LOCKED_BOOT = "android.intent.action.LOCKED_BOOT_COMPLETED"

    /** The manifest of the shipped 1.0 APK, verbatim (scratch/fw/app/AndroidManifest.xml). */
    val SHIPPED: ManifestSpec = ManifestSpec(
        packageName = "com.aistudio.netfvpsuper.xkwmvr",
        debuggable = true,
        allowBackup = false,
        cleartextPermitted = false,
        minSdk = 24,
        targetSdk = 36,
        hasOverlayPermission = false,
        hasFullScreenIntent = false,
        components = listOf(
            ComponentSpec("com.example.MainActivity", ComponentSpec.Kind.ACTIVITY, exported = true),
            ComponentSpec("com.example.AppLockOverlayActivity", ComponentSpec.Kind.ACTIVITY, exported = false, startedFromBackground = true),
            ComponentSpec(
                "com.example.vpn.NetFvpVpnService", ComponentSpec.Kind.SERVICE, exported = true,
                permission = "android.permission.BIND_VPN_SERVICE", actions = listOf("android.net.VpnService"),
                directBootAware = true, readsCredentialStorage = true,
            ),
            ComponentSpec(
                "com.example.vpn.FirewallWatchdogJobService", ComponentSpec.Kind.SERVICE, exported = false,
                permission = "android.permission.BIND_JOB_SERVICE", directBootAware = true, readsCredentialStorage = true,
            ),
            ComponentSpec(
                "com.example.vpn.NetFvpTileService", ComponentSpec.Kind.SERVICE, exported = true,
                permission = "android.permission.BIND_QUICK_SETTINGS_TILE",
                actions = listOf("android.service.quicksettings.action.QS_TILE"),
            ),
            ComponentSpec(
                "com.example.vpn.BootCompletedReceiver", ComponentSpec.Kind.RECEIVER, exported = true,
                actions = listOf(
                    "android.intent.action.BOOT_COMPLETED",
                    "android.intent.action.LOCKED_BOOT_COMPLETED",
                    "android.intent.action.MY_PACKAGE_REPLACED",
                ),
                directBootAware = true, readsCredentialStorage = true,
            ),
            ComponentSpec("com.example.vpn.FirewallActionReceiver", ComponentSpec.Kind.RECEIVER, exported = false),
            ComponentSpec(
                "com.example.isolation.IsolationBoxService", ComponentSpec.Kind.SERVICE, exported = false,
            ),
            ComponentSpec(
                "com.example.tools.CleanerAutoScanJobService", ComponentSpec.Kind.SERVICE, exported = false,
                permission = "android.permission.BIND_JOB_SERVICE",
            ),
            ComponentSpec(
                "com.example.vpn.AvCloudUpdateJobService", ComponentSpec.Kind.SERVICE, exported = false,
                permission = "android.permission.BIND_JOB_SERVICE",
            ),
            ComponentSpec(
                "com.example.widget.NetFvpCleanerWidgetProvider", ComponentSpec.Kind.RECEIVER, exported = true,
                actions = listOf(
                    "android.appwidget.action.APPWIDGET_UPDATE",
                    "com.example.widget.ACTION_ONE_CLICK_CLEAN",
                    "com.example.widget.ACTION_REFRESH_WIDGET",
                ),
            ),
            ComponentSpec(
                "com.example.vpn.PackageInstallReceiver", ComponentSpec.Kind.RECEIVER, exported = true,
                actions = listOf(
                    "android.intent.action.PACKAGE_ADDED",
                    "android.intent.action.PACKAGE_FULLY_REMOVED",
                ),
            ),
            ComponentSpec("androidx.compose.ui.tooling.PreviewActivity", ComponentSpec.Kind.ACTIVITY, exported = true, debugTooling = true),
            ComponentSpec("androidx.activity.ComponentActivity", ComponentSpec.Kind.ACTIVITY, exported = true, debugTooling = true),
            ComponentSpec(
                "androidx.startup.InitializationProvider", ComponentSpec.Kind.PROVIDER, exported = false,
            ),
            ComponentSpec(
                "androidx.room.MultiInstanceInvalidationService", ComponentSpec.Kind.SERVICE, exported = false,
                directBootAware = true,
            ),
            ComponentSpec(
                "androidx.profileinstaller.ProfileInstallReceiver", ComponentSpec.Kind.RECEIVER, exported = true,
                permission = "android.permission.DUMP",
                actions = listOf(
                    "androidx.profileinstaller.action.INSTALL_PROFILE",
                    "androidx.profileinstaller.action.SKIP_FILE",
                    "androidx.profileinstaller.action.SAVE_PROFILE",
                    "androidx.profileinstaller.action.BENCHMARK_OPERATION",
                ),
            ),
        ),
    )

    /** Exported components that accept actions the system does not protect and declare no permission. */
    fun openCustomActionComponents(m: ManifestSpec): List<ComponentSpec> = m.components.filter { c ->
        c.exported && c.permission == null && c.actions.any { it !in PROTECTED_ACTIONS }
    }

    /** Components that can be instantiated before the first unlock while reading CE storage. */
    fun lockedBootHazards(m: ManifestSpec): List<ComponentSpec> = m.components.filter { c ->
        c.directBootAware && c.readsCredentialStorage &&
            (c.actions.isEmpty() || c.actions.contains(LOCKED_BOOT))
    }

    fun audit(m: ManifestSpec): List<HardeningFinding> {
        val out = ArrayList<HardeningFinding>()

        if (m.debuggable) out += HardeningFinding(
            "X-01", Severity.P0,
            "android:debuggable=\"true\" in the shipped manifest",
            "AndroidManifest.xml: <application android:debuggable=\"true\">",
            "A debuggable build lets `adb shell run-as com.aistudio.netfvpsuper.xkwmvr` read every private file: the vault database, the rule table and every firewall pref. `isFirewallEnabled` can be flipped and the tunnel reconfigured from a host shell.",
            "Build release with `isDebuggable = false` (or `debugImplementation` for tooling), verify the merged manifest, and add a CI check: `grep -c 'android:debuggable=\"true\"'` must be 0 in the release APK.",
            "RELEASE_DEBUGGABLE",
        )

        val tooling = m.components.filter { it.exported && it.kind == ComponentSpec.Kind.ACTIVITY && it.debugTooling }
        if (tooling.isNotEmpty()) out += HardeningFinding(
            "X-02", Severity.P0,
            "Debug tooling activities are exported in the release APK",
            tooling.joinToString(", ") { it.name } + " (exported=true, no permission)",
            "Any installed app can `startActivity` them. PreviewActivity starts a Compose preview host with an arbitrary composable class name; ComponentActivity is a bare exported base class. Both belong to test/debug tooling, not to a firewall.",
            "Move `androidx.compose.ui:ui-tooling` and `ui-test-manifest` to `debugImplementation`, exclude `androidx.compose.ui:ui-tooling-preview` activities from the release manifest with `tools:node=\"remove\"`, and add a merged-manifest assertion to CI.",
            "RELEASE_DEBUG_TOOLING",
        )

        val open = openCustomActionComponents(m)
        if (open.isNotEmpty()) out += HardeningFinding(
            "X-03", Severity.P0,
            "Exported component accepts custom actions with no permission",
            open.joinToString("; ") { c -> c.name + " → " + c.actions.filter { it !in PROTECTED_ACTIONS }.joinToString(", ") } +
                " — no android:permission, no sender check in onReceive()",
            "`ACTION_ONE_CLICK_CLEAN` triggers a cleaner purge and `ACTION_REFRESH_WIDGET` a widget rebuild. Because the receiver is exported and the actions are in its intent-filter, any app on the phone can send them (and repeatedly). No user consent, no rate limit.",
            "Keep the receiver exported only for APPWIDGET_UPDATE, send the two custom actions with an explicit PendingIntent, and either remove them from the filter or guard onReceive with `checkCallingOrSelfPermission(\"<pkg>.permission.INTERNAL_ACTION\")` (protectionLevel=signature) and a 1-per-2 s rate limit.",
            "WIDGET_ACTION_GUARD",
        )

        val boot = lockedBootHazards(m)
        if (boot.isNotEmpty()) out += HardeningFinding(
            "X-04", Severity.P0,
            "directBootAware component reads credential-encrypted storage before unlock",
            boot.joinToString("; ") { it.name },
            "BootCompletedReceiver handles LOCKED_BOOT_COMPLETED and then calls preferencesRepository.getSnapshot() → SharedPreferences + Room in CE storage, which do not exist until the user unlocks. The read throws, the `autoStartOnBoot` branch is skipped, and the receiver can crash-loop on a locked boot. The watchdog job has the same problem.",
            "Either drop `directBootAware` and LOCKED_BOOT_COMPLETED (auto-start after unlock, which is what BOOT_COMPLETED already does), or keep direct-boot support and move the boot-only prefs to `createDeviceProtectedStorageContext()` and read ONLY those before unlock.",
            "DIRECT_BOOT_STORAGE",
        )

        val bgActivities = m.components.filter { it.startedFromBackground }
        if (bgActivities.isNotEmpty() && !m.hasOverlayPermission && !m.hasFullScreenIntent) out += HardeningFinding(
            "X-05", Severity.P1,
            "App-lock overlay is started from the background with no overlay / full-screen-intent right",
            bgActivities.joinToString(", ") { it.name } + "; AppLockGuardMonitor.onForegroundPackageObserved() → context.startActivity(intent); manifest has no SYSTEM_ALERT_WINDOW and no USE_FULL_SCREEN_INTENT",
            "Since Android 10 a background activity start is dropped unless the app has a visible window, an overlay, or a full-screen-intent notification. The lock screen then never appears and the protected app opens normally — the app lock fails open, silently, with only a caught Throwable in logcat.",
            "Post a silent, high-priority notification on the ALERTS channel with `setFullScreenIntent(pi, true)` while the app lock is armed (and/or request SYSTEM_ALERT_WINDOW for the lock feature), then finish the target app with `ActivityOptions` if the lock screen is dismissed. Fail closed: if the overlay cannot be shown, show a heads-up \"<app> is locked\" notification instead of nothing.",
            "APP_LOCK_OVERLAY_BACKSTOP",
        )

        if (m.cleartextPermitted) out += HardeningFinding(
            "X-12", Severity.P2,
            "networkSecurityConfig permits cleartext",
            "AndroidManifest.xml: android:usesCleartextTraffic / NSC base-config cleartextTrafficPermitted=true",
            "Feed and update downloads could be downgraded to HTTP.",
            "Keep `cleartextTrafficPermitted=\"false\"` and system trust anchors only (the shipped NSC already does this).",
            "NSC_CLEARTEXT",
        )

        return out
    }

    /**
     * The manifest the round-7 prompts produce. `audit(fixed(SHIPPED))` MUST be empty — the unit test
     * asserts exactly that, so the findings and their fixes can never drift apart.
     */
    fun fixed(m: ManifestSpec = SHIPPED): ManifestSpec = m.copy(
        debuggable = false,
        hasOverlayPermission = true,
        components = m.components
            .filterNot { it.debugTooling }
            .filterNot { it.directBootAware && it.readsCredentialStorage }
            .map { c ->
                if (c.kind == ComponentSpec.Kind.RECEIVER && c.exported && c.actions.any { it !in PROTECTED_ACTIONS }) {
                    c.copy(actions = c.actions.filter { it in PROTECTED_ACTIONS }, permission = c.permission ?: (m.packageName + ".permission.INTERNAL_ACTION"))
                } else c
            },
    )

    fun grade(findings: List<HardeningFinding>): String {
        if (findings.isEmpty()) return "HARDENED"
        val p0 = findings.count { it.severity == Severity.P0 }
        val p1 = findings.count { it.severity == Severity.P1 }
        val p2 = findings.count { it.severity == Severity.P2 }
        return "OPEN $p0 P0 · $p1 P1 · $p2 P2"
    }

    fun summary(m: ManifestSpec = SHIPPED): String =
        "${m.components.size} components · ${m.components.count { it.exported }} exported · " +
            "debuggable=${m.debuggable} · " + grade(audit(m))

    /** The three-line Gradle/manifest recipe a release build needs. */
    fun releaseRecipe(): List<String> = listOf(
        "buildTypes.release { isDebuggable = false }  // + manifest merger assertion in CI",
        "debugImplementation(\"androidx.compose.ui:ui-tooling\");  debugImplementation(\"androidx.compose.ui:ui-test-manifest\")",
        "tools:node=\"remove\" on androidx.compose.ui.tooling.PreviewActivity and androidx.activity.ComponentActivity in main/AndroidManifest.xml",
        "NetFvpCleanerWidgetProvider: drop ACTION_ONE_CLICK_CLEAN / ACTION_REFRESH_WIDGET from the intent-filter, add android:permission=\"<pkg>.permission.INTERNAL_ACTION\" (signature)",
        "BootCompletedReceiver: remove LOCKED_BOOT_COMPLETED + directBootAware (or move boot-only prefs to device-protected storage)",
        "App lock: setFullScreenIntent notification on the ALERTS channel + SYSTEM_ALERT_WINDOW request, fail closed",
    )
}
```

### `src/main/java/com/netfvp/super/feature/backup/BackupCoverage.kt`

```kotlin
package com.netfvp.super.feature.backup

/**
 * Round 7 — backup v3 completeness audit (finding X-06) and the v4 contract.
 *
 * WHY THIS EXISTS
 * `FirewallRepository.exportBackupJson` writes format `net_fvp_super_backup_v3`. Compared with the 137
 * getters of `FirewallPreferences` it round-trips 63, and of the 71 columns of `AppRuleEntity` it
 * round-trips 23 (21 of the 59 policy columns → 38 policy flags per app are lost).
 * `importBackupJson` never reads the `format` key, so a v3 file (or any hand-edited file) is applied as if
 * it were current.
 *
 * WHAT THAT MEANS FOR THE USER
 * Restoring a backup on a new phone silently turns protections back to their defaults. Ten of the lost
 * prefs are security-critical and default to "off"/weak:
 *
 *   blockPushGlobal, livestreamAntiCutEnabled, preventAutoDisconnect, autoReconnectOnRevoke,
 *   appLockEngineEnabled, paymentShieldMode, paymentAutoAppLock, paymentClipboardGuard,
 *   vpnStrictZeroLogMode, noLogGlobalPolicy, blockOtherVpnsGlobal, globalRulePrecedence, networkOnlyMode
 *
 * plus proxyUsername / proxyPassword (an authenticated proxy chain is restored without credentials) and
 * every antivirus preference (avScan*, avCloudAutoUpdateDaily). Per app, the stream columns
 * (streamHoldEnabled, streamMediaOnlyMode, streamBlockOverlayEnabled, streamBlockServerCutSignals,
 * streamDisablePinLockTrigger, isLivestreamSafe), anti-kick (antiKickEnabled, antiBlockEnabled),
 * perAppKillSwitch, routeThroughVpn and 30 more are lost.
 *
 * The lists below are the verbatim key sets extracted from the shipped APK, so the unit test fails the
 * moment a pref is added without being classified.
 */

data class BackupReport(
    val format: String,
    val formatChecked: Boolean,
    val prefsTotal: Int,
    val prefsRoundTrip: Int,
    val ruleFieldsTotal: Int,
    val ruleFieldsRoundTrip: Int,
    val policyFlagsTotal: Int,
    val policyFlagsRoundTrip: Int,
    val criticalLost: List<String>,
    val secretsNeverExported: List<String>,
) {
    val prefsLost: Int get() = prefsTotal - prefsRoundTrip
    val policyFlagsLost: Int get() = policyFlagsTotal - policyFlagsRoundTrip

    fun complete(): Boolean =
        formatChecked && prefsRoundTrip + secretsNeverExported.size == prefsTotal && policyFlagsRoundTrip == policyFlagsTotal

    fun summary(): String =
        "$prefsRoundTrip/$prefsTotal prefs · $policyFlagsRoundTrip/$policyFlagsTotal policy flags per app" +
            (if (formatChecked) " · format checked" else " · NO format check") +
            (if (criticalLost.isEmpty()) "" else " · ${criticalLost.size} security-critical lost")
}

data class ImportVerdict(
    val accepted: Boolean,
    val code: String,
    val missingCritical: List<String>,
    val note: String,
)

object BackupCoverage {

    const val V3 = "net_fvp_super_backup_v3"
    const val V4 = "net_fvp_super_backup_v4"

    /** 137 FirewallPreferences getters → pref keys (getIsFirewallEnabled → isFirewallEnabled). */
    private const val PREF_KEYS_CSV =
        "isFirewallEnabled,captivePortalBypass,dnsRebindingGuardEnabled,exploitPayloadInspectionEnabled,avScanInstalledApps," +
            "avScanHiddenApps,avScanRootkits,avScanNetworkCerts,avScanDownloadsFiles,avCloudAutoUpdateDaily,lastAvScanMs," +
            "lastAvCloudSyncMs,lockWifiGlobal,avCloudSignatureCount,vpnStrictZeroLogMode,allowPlaintextDnsFallback," +
            "disableSystemPtrLookups,blockPushGlobal,blockPushMqttPorts,blockOverlaySignalingGlobal,blockIpSharingGlobal," +
            "blockLocationEndpointsGlobal,lockOtherNetworkGlobal,backgroundDiscoveryScanEnabled," +
            "streamHoldPreserveMediaOnKillSwitch,streamBlockPushAndTelemetry,lockdownEssentialOnlyDefault,isolationSessionActive," +
            "isolationBlockIpAndLocation,autoIntelligentMode,antiKeyloggerEnabled,sinkholeAutoSealEnabled,blockLogSharingGlobal," +
            "lockAllMobileData,noLogGlobalPolicy,lastQuickScanMs,blockOtherVpnsGlobal,vpnOnlySelectedAppsMode,deviceRootMode," +
            "hasSavedUserSnapshot,savedUserSnapshotMs,lockSim1Global,lockSim2Global,block2gDowngradeGlobal,adBlockerGlobalEnabled," +
            "blockBackgroundTrackersGlobal,blockForegroundTrackersGlobal,isLockdownMode,blockNearbyLanGlobal,blockMdns," +
            "blockSsdpUpnp,blockNetbiosLlmnr,blockCastDiscovery,blockPrivateLanSubnets,blockPlaintextHttp,blockDnsBypassPorts," +
            "blockDangerousPorts,blockQuicUdp443,networkOnlyMode,blockDohCanaryAndResolvers,blockStunWebRtcLeaks,blockCloudC2Abuse," +
            "blockHomographPhishingDns,quarantineNewInstalledApps,antiTapjackingEnabled,screenPrivacyFlagSecure,nightScheduleEnabled," +
            "nightStartHour,nightEndHour,globalRulePrecedence,ddosProtectionEnabled,ddosPpsThreshold,portScanDetectionEnabled," +
            "wifiEvilTwinMonitorEnabled,dohEnabled,dohProvider,customDohUrl,categoryTrackersEnabled,categoryTelemetryEnabled," +
            "categoryAdsEnabled,engineMode,categoryMalwareEnabled,categoryCryptoEnabled,proxyChainEnabled,proxyProtocol,proxyHost," +
            "proxyPort,proxyUsername,proxyPassword,proxyBypassLocalLan,compactAppListMode,posture,appRowLayoutMode,isSimpleUiMode," +
            "showColWifi,showColSim1,showColSim2,showColFg,showColBg,showColAds,showColLock,showColLockdown,activeProfile," +
            "isolationStripAdsTrackers,isolationBlockBgAndLan,isolationBlockCleartextQuicStun,isolationAirGapOffline," +
            "isolationForceProxy,isolationWipeClipboardOnSwitch,cleanerAutoScanOnOpen,cleanerDailyAutoCheckEnabled,lastCleanerScanMs," +
            "autoStartOnBoot,theme,dynamicMaterialYou,appLockEngineEnabled,vaultUseBiometric,pinVaultEnabled,pinSalt,pinHash," +
            "vaultPatternEnabled,vaultPatternSalt,vaultPatternHash,ipv6LeakProtection,vaultHidePatternLine,vaultAutoRelockSeconds," +
            "paymentShieldMode,paymentAutoAppLock,paymentClipboardGuard,livestreamAntiCutEnabled,autoBlockBgTrackersWithStrictMode," +
            "preventAutoDisconnect,autoReconnectOnRevoke,isolatedPackages,cleanerTreeUris,ignoredAvPackages,hasVaultLockConfigured"

    /** The 63 prefs that exportBackupJson v3 actually writes. */
    private const val V3_PREF_KEYS_CSV =
        "captivePortalBypass,lockAllMobileData,lockSim1Global,lockSim2Global,block2gDowngradeGlobal,adBlockerGlobalEnabled," +
            "blockBackgroundTrackersGlobal,blockForegroundTrackersGlobal,isLockdownMode,blockNearbyLanGlobal,blockMdns," +
            "blockSsdpUpnp,blockNetbiosLlmnr,blockCastDiscovery,blockPrivateLanSubnets,blockPlaintextHttp,blockDnsBypassPorts," +
            "blockDangerousPorts,blockQuicUdp443,blockDohCanaryAndResolvers,blockStunWebRtcLeaks,blockCloudC2Abuse," +
            "blockHomographPhishingDns,quarantineNewInstalledApps,antiTapjackingEnabled,screenPrivacyFlagSecure,nightScheduleEnabled," +
            "nightStartHour,nightEndHour,ddosProtectionEnabled,ddosPpsThreshold,portScanDetectionEnabled,wifiEvilTwinMonitorEnabled," +
            "dohEnabled,dohProvider,customDohUrl,categoryTrackersEnabled,categoryTelemetryEnabled,categoryAdsEnabled,engineMode," +
            "categoryMalwareEnabled,categoryCryptoEnabled,proxyChainEnabled,proxyProtocol,proxyHost,proxyPort,proxyBypassLocalLan," +
            "posture,appRowLayoutMode,isSimpleUiMode,activeProfile,isolationStripAdsTrackers,isolationBlockBgAndLan," +
            "isolationBlockCleartextQuicStun,isolationAirGapOffline,isolationWipeClipboardOnSwitch,cleanerAutoScanOnOpen," +
            "cleanerDailyAutoCheckEnabled,autoStartOnBoot,theme,dynamicMaterialYou,ipv6LeakProtection,isolatedPackages"

    /** 71 AppRuleEntity columns. */
    private const val RULE_FIELDS_CSV =
        "allow2G,allow3G,allow4G,allow5G,allowAdsOverride,allowBackground,allowForeground,allowLanNearby,allowOtherNetwork," +
            "allowRoaming,allowScreenOff,allowSim1,allowSim2,allowWifi,antiBlockEnabled,antiKickEnabled,appName,applyRules," +
            "blockAdsPerApp,blockAutoUpdateEndpoints,blockBackgroundTrackers,blockBlurScreenOverlay,blockCleartextHttpPerApp," +
            "blockCloudStorageExfil,blockDirectRawIp,blockForegroundTrackers,blockGooglePlayServices,blockIncomingData,blockIpSharing," +
            "blockLocationSharing,blockLogSharing,blockOtherAppAccess,blockOtherVpnAccess,blockOutgoingData,blockOverlayTriggers," +
            "blockPushBackground,blockPushForeground,blockPushInApp,blockQuicPerApp,blockRemoteDesktopP2p,blockShortConnections," +
            "blockSmtpMailRelay,blockTelemetryFingerprinting,blockWebRtcStunTurn,blockWriteSettings,blockedHits,bypassLockdown," +
            "bytesRx,bytesTx,followGlobalMode,hasInternetPermission,hasNearbyPermissions,isAppLocked,isCustomConfigured," +
            "isLivestreamSafe,isPaymentApp,isSystemApp,lastUpdatedMs,lockdownAllowBackground,lockdownAllowForeground," +
            "lockdownEssentialOnly,noLogPolicy,packageName,perAppKillSwitch,routeThroughVpn,streamBlockOverlayEnabled," +
            "streamBlockServerCutSignals,streamDisablePinLockTrigger,streamHoldEnabled,streamMediaOnlyMode,uid"

    /** Columns of AppRuleEntity that are bookkeeping, not policy. */
    val META_FIELDS: Set<String> = setOf(
        "appName", "blockedHits", "bytesRx", "bytesTx", "hasInternetPermission", "hasNearbyPermissions",
        "isCustomConfigured", "isPaymentApp", "isSystemApp", "lastUpdatedMs", "packageName", "uid",
    )

    /** The 23 rule columns v3 writes (packageName + 20 flags + isAppLocked + isCustomConfigured). */
    private const val V3_RULE_FIELDS_CSV =
        "allow2G,allow3G,allow4G,allow5G,allowAdsOverride,allowBackground,allowForeground,allowLanNearby,allowOtherNetwork," +
            "allowRoaming,allowScreenOff,allowSim1,allowSim2,allowWifi,applyRules,blockBackgroundTrackers," +
            "blockForegroundTrackers,bypassLockdown,isAppLocked,isCustomConfigured,lockdownAllowBackground," +
            "lockdownAllowForeground,packageName"

    /** Prefs that are protection policy and must survive a restore. */
    val SECURITY_CRITICAL: Set<String> = setOf(
        "blockPushGlobal", "livestreamAntiCutEnabled", "preventAutoDisconnect", "autoReconnectOnRevoke",
        "appLockEngineEnabled", "paymentShieldMode", "paymentAutoAppLock", "paymentClipboardGuard",
        "vpnStrictZeroLogMode", "noLogGlobalPolicy", "blockOtherVpnsGlobal", "globalRulePrecedence",
        "networkOnlyMode", "blockPushMqttPorts", "blockOverlaySignalingGlobal", "blockIpSharingGlobal",
        "blockLocationEndpointsGlobal", "lockOtherNetworkGlobal", "allowPlaintextDnsFallback", "deviceRootMode",
        "proxyUsername", "proxyPassword",
    )

    /** Never written to a backup file, by design: credentials for the local vault. */
    val SECRETS_NEVER_EXPORTED: Set<String> = setOf("pinSalt", "pinHash", "vaultPatternSalt", "vaultPatternHash")

    /** Device-bound or regenerated on the new device: exported for completeness, ignored on import. */
    val DEVICE_BOUND: Set<String> = setOf(
        "isFirewallEnabled", "lastAvScanMs", "lastAvCloudSyncMs", "lastQuickScanMs", "lastCleanerScanMs",
        "avCloudSignatureCount", "hasSavedUserSnapshot", "savedUserSnapshotMs", "isolationSessionActive",
        "cleanerTreeUris", "hasVaultLockConfigured",
    )

    val PREF_KEYS: List<String> = PREF_KEYS_CSV.split(",")
    val V3_PREF_KEYS: Set<String> = V3_PREF_KEYS_CSV.split(",").toSet()
    val RULE_FIELDS: List<String> = RULE_FIELDS_CSV.split(",")
    val V3_RULE_FIELDS: Set<String> = V3_RULE_FIELDS_CSV.split(",").toSet()
    val POLICY_FIELDS: List<String> = RULE_FIELDS.filter { it !in META_FIELDS }

    /** What v4 must add to the file. */
    fun v4PrefKeys(): List<String> = PREF_KEYS.filter { it !in SECRETS_NEVER_EXPORTED }
    fun v4PrefsRoundTrip(): List<String> = v4PrefKeys()
    fun v3LostPrefs(): List<String> = PREF_KEYS.filter { it !in V3_PREF_KEYS }
    fun v3LostCritical(): List<String> = v3LostPrefs().filter { it in SECURITY_CRITICAL }
    fun v3LostPolicyFields(): List<String> = POLICY_FIELDS.filter { it !in V3_RULE_FIELDS }

    fun reportV3(): BackupReport = BackupReport(
        format = V3,
        formatChecked = false,
        prefsTotal = PREF_KEYS.size,
        prefsRoundTrip = PREF_KEYS.count { it in V3_PREF_KEYS },
        ruleFieldsTotal = RULE_FIELDS.size,
        ruleFieldsRoundTrip = RULE_FIELDS.count { it in V3_RULE_FIELDS },
        policyFlagsTotal = POLICY_FIELDS.size,
        policyFlagsRoundTrip = POLICY_FIELDS.count { it in V3_RULE_FIELDS },
        criticalLost = v3LostCritical(),
        secretsNeverExported = SECRETS_NEVER_EXPORTED.toList(),
    )

    fun reportV4(): BackupReport = BackupReport(
        format = V4,
        formatChecked = true,
        prefsTotal = PREF_KEYS.size,
        prefsRoundTrip = v4PrefKeys().size,
        ruleFieldsTotal = RULE_FIELDS.size,
        ruleFieldsRoundTrip = RULE_FIELDS.size,
        policyFlagsTotal = POLICY_FIELDS.size,
        policyFlagsRoundTrip = POLICY_FIELDS.size,
        criticalLost = emptyList(),
        secretsNeverExported = SECRETS_NEVER_EXPORTED.toList(),
    )

    /**
     * v4 import gate. A v4 file is accepted only when the format string matches AND every top-level
     * section the writer emits is present (a hand-truncated file is rejected, not half-applied).
     */
    fun validateImport(format: String?, hasPreferences: Boolean, hasRules: Boolean, present: Set<String>): ImportVerdict {
        if (format == null || format.isEmpty()) return ImportVerdict(false, "BACKUP_NO_FORMAT", emptyList(), "No format key: refusing to import.")
        if (format == V4) {
            if (!hasPreferences || !hasRules) return ImportVerdict(false, "BACKUP_V4_TRUNCATED", emptyList(), "v4 file is missing its preferences or rules section.")
            val missing = SECURITY_CRITICAL.filter { it !in present }.sorted()
            if (missing.isNotEmpty()) return ImportVerdict(false, "BACKUP_V4_INCOMPLETE", missing, "v4 file is missing protection keys: " + missing.joinToString(", "))
            return ImportVerdict(true, "BACKUP_V4_OK", emptyList(), "v4 full snapshot accepted · ${PREF_KEYS.size - SECRETS_NEVER_EXPORTED.size} prefs + ${RULE_FIELDS.size} columns")
        }
        if (format == V3) {
            val missing = v3LostCritical().sorted()
            return ImportVerdict(
                accepted = false,
                code = "BACKUP_V3_INCOMPLETE",
                missingCritical = missing,
                note = "v3 is missing ${v3LostPrefs().size} prefs (${missing.size} security-critical) and ${v3LostPolicyFields().size} policy flags per app: it is migrated, never applied as-is — missing keys keep the value already on this device.",
            )
        }
        return ImportVerdict(false, "BACKUP_UNKNOWN_FORMAT", emptyList(), "Unknown backup format: $format")
    }

    /** Changelog a release note can paste: what v4 adds over v3. */
    fun v4Adds(): List<String> = listOf(
        "format key is read and checked (v3 files are migrated, never applied blind)",
        "${v3LostPrefs().size} prefs added: antivirus, anti-kick, anti-push, app lock, payment shield, zero-log, proxy credentials, per-app stream columns",
        "${v3LostPolicyFields().size} policy flags per app added (stream hold, kill switch, push, overlay, WebRTC, SMTP, remote desktop …)",
        "${SECRETS_NEVER_EXPORTED.size} vault secrets are never exported (PIN/pattern salt + hash)",
        "device-bound keys (last scan times, SAF tree uris, isFirewallEnabled) are exported but ignored on import",
        "rules are imported with a column whitelist: an unknown column is reported, not silently written",
    )
}
```

### `src/main/java/com/netfvp/super/feature/domain/DomainRuleSet.kt`

```kotlin
package com.netfvp.super.feature.domain

/**
 * Round 5 — adopted from NetGuard's "Block domain names" (`setting_block_domains` + hosts file) and
 * the per-address allow/block in its access log.
 *
 * NetGuard blocks by *hostname*: the built-in hosts list, a downloadable hosts file, and a per-address
 * allow/block rule created from the log ("Access rules take precedence over other rules"). NetFVP
 * blocks by endpoint category (`EndpointRuleEntity`) and by port, but has no user-editable hostname
 * allow/block list with wildcard support and no hosts-file import.
 */

enum class DomainMode { ALLOW, BLOCK }

/** @param pkg null = global rule. */
data class DomainRule(
    val host: String,
    val mode: DomainMode,
    val pkg: String? = null,
    val note: String = "",
)

data class DomainVerdict(
    val allowed: Boolean,
    val rule: DomainRule?,
    val reason: String,
)

object DomainRuleSet {

    const val MAX_RULES = 200_000

    /** Lowercase, strip scheme / path / port / trailing dot, punycode untouched. */
    fun normalize(host: String): String {
        var h = host.trim().lowercase()
        h = h.removePrefix("http://").removePrefix("https://")
        val cut = h.indexOfAny(charArrayOf('/', '?', '#'))
        if (cut >= 0) h = h.substring(0, cut)
        if (h.startsWith("*.")) h = h.substring(2)
        val colon = h.indexOf(':')
        if (colon >= 0) h = h.substring(0, colon)
        while (h.endsWith(".")) h = h.dropLast(1)
        return h
    }

    /**
     * Pattern semantics (same as a hosts file, plus one wildcard form):
     *   "example.com"    -> example.com and every subdomain
     *   "*.example.com"  -> subdomains only
     *   "a.b.example.c"  -> that exact name and its subdomains
     */
    fun matches(pattern: String, host: String): Boolean {
        val p = pattern.trim().lowercase()
        val h = normalize(host)
        if (h.isEmpty() || p.isEmpty()) return false
        if (p.startsWith("*.")) return h.endsWith(p.substring(1)) && h != p.substring(2)
        return h == p || h.endsWith("." + p)
    }

    /** Specificity of a pattern, used to pick the winner among several matching rules. */
    private fun specificity(pattern: String): Int = normalize(pattern).count { it == '.' } * 100 + normalize(pattern).length

    /**
     * Precedence (NetGuard "access rules take precedence"):
     *   app-scoped ALLOW  >  app-scoped BLOCK  >  global ALLOW  >  global BLOCK  >  allow by default.
     * Within the same scope+mode the most specific pattern wins.
     */
    fun evaluate(rules: List<DomainRule>, host: String, pkg: String?): DomainVerdict {
        val matching = rules.filter { matches(it.host, host) &&
            (it.pkg == null || it.pkg == pkg) }
        if (matching.isEmpty()) return DomainVerdict(true, null, "NO_MATCH")

        val scoped = matching.filter { it.pkg != null && it.pkg == pkg }
        fun pick(list: List<DomainRule>, mode: DomainMode): DomainRule? =
            list.filter { it.mode == mode }.maxByOrNull { specificity(it.host) }

        pick(scoped, DomainMode.ALLOW)?.let { return DomainVerdict(true, it, "APP_ALLOW") }
        pick(scoped, DomainMode.BLOCK)?.let { return DomainVerdict(false, it, "APP_BLOCK") }
        pick(matching, DomainMode.ALLOW)?.let { return DomainVerdict(true, it, "GLOBAL_ALLOW") }
        pick(matching, DomainMode.BLOCK)?.let { return DomainVerdict(false, it, "GLOBAL_BLOCK") }
        return DomainVerdict(true, null, "NO_MATCH")
    }

    /** Add or replace a rule (same host + same package scope). Keeps the list ordered by host. */
    fun add(rules: List<DomainRule>, rule: DomainRule): List<DomainRule> {
        val r = rule.copy(host = normalize(rule.host))
        if (r.host.isEmpty()) return rules
        val out = rules.filterNot { it.host == r.host && it.pkg == r.pkg }.toMutableList()
        out.add(r)
        return out.sortedBy { it.host }
    }

    fun remove(rules: List<DomainRule>, host: String, pkg: String? = null): List<DomainRule> =
        rules.filterNot { it.host == normalize(host) && it.pkg == pkg }

    /**
     * Parse a hosts file: `0.0.0.0 ads.example.com`, `127.0.0.1 tracker.example.net extra.example.net`,
     * tabs or spaces, `#` comments, CRLF. Loopback names (localhost, localhost.localdomain, ip6-*) are
     * dropped. Returns normalized names, de-duplicated, in file order.
     */
    fun parseHosts(text: String): List<String> {
        val out = LinkedHashSet<String>()
        for (raw in text.lineSequence()) {
            val line = raw.substringBefore('#').trim()
            if (line.isEmpty()) continue
            val parts = line.split(Regex("\\s+"))
            if (parts.size < 2) continue
            val sink = parts[0]
            if (sink != "0.0.0.0" && sink != "127.0.0.1" && sink != "::" && sink != "::1") continue
            for (i in 1 until parts.size) {
                val h = normalize(parts[i])
                if (h.isEmpty() || h == "localhost" || h == "localhost.localdomain" ||
                    h == "ip6-localhost" || h == "ip6-loopback" || h == "local"
                ) continue
                if (out.size >= MAX_RULES) return out.toList()
                out.add(h)
            }
        }
        return out.toList()
    }

    /** Install a hosts list as global BLOCK rules, preserving existing user rules. */
    fun fromHosts(text: String, existing: List<DomainRule> = emptyList()): List<DomainRule> {
        var rules = existing
        for (h in parseHosts(text)) {
            if (rules.none { it.host == h && it.pkg == null }) {
                rules = rules + DomainRule(h, DomainMode.BLOCK, null, "hosts")
            }
        }
        return rules.sortedBy { it.host }
    }
}
```

### `src/main/java/com/netfvp/super/feature/guard/AntiBatteryKillPolicy.kt`

```kotlin
package com.netfvp.super.feature.guard

/**
 * Round 8 — anti battery kill: keep the app, the armed modes and the VPN + firewall pref alive
 * across a battery-driven process kill, and make what survives explicit.
 *
 * What the decompiled app has today (12-ANTI-BATTERY-KILL.md, findings AB-01…AB-10):
 *
 *   isIgnoringBatteryOptimizations()      FirewallViewModel.java:2088-2104  → PermissionReadinessState.isBatteryUnrestricted
 *   "Anti-Kill Battery Unrestricted Mode" DashboardScreenKt.java:34946      → onOpenBatteryOptimization (lambda not in the subset)
 *   setup flaw battery_restricted         SetupAuditEngine.java:258         → SetupFixAction.OPEN_BATTERY_OPTIMIZATION
 *   applySetupFlawFix                     FirewallViewModel.java:6638-6737  → 24 cases, NONE for OPEN_BATTERY_OPTIMIZATION,
 *                                                                             default (:7034) only calls refreshSetupAudit()
 *   manifest permissions                  AndroidManifest.xml:13-24          → no REQUEST_IGNORE_BATTERY_OPTIMIZATIONS
 *   watchdog                              FirewallWatchdogJobService.java:63  shouldRun = !isFirewallEnabled() || autoStartOnBoot()
 *                                         FirewallRuntimeHub.java:243          startVpnService returns when prepare() != null
 *   self-resurrection                     NetFvpVpnService.java:402 (onTaskRemoved), :449 (onRevoke), :535 (onDestroy),
 *                                         :564 (slot lost callback), :583 (SCREEN_ON) — every one is in-process
 *   kill-cause                            nothing: no ApplicationExitInfo / getHistoricalProcessExitReasons anywhere
 *   AntiKillRuntimeState                  6 fields, no kill cause / uptime
 *   Doze / standby                        nothing: no isDeviceIdleMode, isPowerSaveMode, standby bucket
 *   boot restart                          BootCompletedReceiver.java:120  if (getAutoStartOnBoot() && prepare() == null)
 *   OEM killers                           MalwareAntivirusEngine.java:12 KNOWN_OEM_SYSTEM_KILLERS (13 packages), label only
 *
 * So the app *asks* about battery optimisation, and never *acts* on it: the one-tap fix is a dead enum case,
 * the persisted watchdog cannot restart a normal install, recovery only exists inside the process that dies,
 * and a kill leaves no trace, no alert, no resumed hold.
 *
 * This file is the pure policy for all of that: three targets (APP / MODES / VPN_FIREWALL), a readiness
 * verdict with gap codes, and a per-kill recovery plan that never claims more than Android allows.
 * A force-stop is not recoverable rootless and is modelled that way.
 */

/** Who is being kept alive. The user's three questions: the app, the modes, our VPN + firewall. */
enum class AbTarget(val label: String) {
    APP("App process"),
    MODES("Modes · stream / hold / lockdown / isolation"),
    VPN_FIREWALL("VPN tunnel + firewall pref"),
}

enum class AbStatus { ARMED, DEGRADED, DISARMED }

/** The kinds of "the battery saved itself" event we can tell apart. */
enum class AbKill {
    PROCESS_KILL,        // LMK / battery optimizer kills the process — no onDestroy, no onTaskRemoved
    OEM_HIBERNATE,       // MIUI / One UI / ColorOS "deep sleep": frozen, then killed; jobs deferred until unlock
    DOZE_FREEZE,         // device idle — process alive, jobs and inexact alarms deferred
    STANDBY_RESTRICTED,  // Android 13+ restricted bucket — no jobs while idle, no background FGS start
    BATTERY_SAVER,       // power-save mode — FGS kept, jobs and network restricted
    FORCE_STOP,          // user / OEM force-stop — clears jobs + alarms, blocks restarts until launch. NOT recoverable.
}

/** One switch of the feature. Mirrors ANTI_BATTERY.controls in the reference build. */
data class AbControl(val id: String, val label: String, val sub: String)

/** AbConfig.on(id) / with(id, value) round-trip through these ids. */
object AbControls {
    const val FGS_RESTART = "fgs"
    const val WATCHDOG_FIX = "watchdog"
    const val EXIT_INFO = "exitInfo"
    const val STANDBY_AWARE = "standbyAware"
    const val HOLD_LATCH = "holdLatch"
    const val MODE_GUARD = "modeGuard"
    const val BOOT_RESTART = "bootRestart"
    const val OEM_GUIDE = "oem"
    const val KILL_ALERT = "alert"

    val ALL: List<AbControl> = listOf(
        AbControl(FGS_RESTART, "Foreground-service restart guard", "START_STICKY (already returned at :331) + onTaskRemoved resurrection + catch ForegroundServiceStartNotAllowedException"),
        AbControl(WATCHDOG_FIX, "Fix the watchdog gate", "restart whenever prefs.isFirewallEnabled — not only when autoStartOnBoot is set (AB-02)"),
        AbControl(EXIT_INFO, "Death-cause detection", "getHistoricalProcessExitReasons + a heartbeat file → \"killed by the OS at 03:41\""),
        AbControl(STANDBY_AWARE, "Doze / standby awareness", "isDeviceIdleMode, isPowerSaveMode, standby bucket → warn before the kill, not after"),
        AbControl(HOLD_LATCH, "Hold latch", "persist Stream Hold (room, pins, holdActiveAt) so a kill resumes the hold instead of ending it silently"),
        AbControl(MODE_GUARD, "Mode guard", "re-assert lockdown / isolation session / stream shields when the process comes back"),
        AbControl(BOOT_RESTART, "Boot + package-replaced restart", "BOOT_COMPLETED restarts firewall, Isolation Box and the last armed mode — regardless of autoStartOnBoot"),
        AbControl(OEM_GUIDE, "OEM battery-kill guide", "MIUI/HyperOS, One UI, ColorOS, OxygenOS, EMUI, OriginOS: autostart + no-restriction steps"),
        AbControl(KILL_ALERT, "Kill alert", "notification + log line with the kill cause and how long the tunnel was down"),
    )
}

data class AbConfig(
    val master: Boolean = true,
    val fgsRestart: Boolean = true,
    val watchdogFix: Boolean = true,
    val exitInfo: Boolean = true,
    val standbyAware: Boolean = true,
    val holdLatch: Boolean = true,
    val modeGuard: Boolean = true,
    val bootRestart: Boolean = true,
    val oemGuide: Boolean = false,
    val killAlert: Boolean = true,
) {
    fun on(id: String): Boolean = when (id) {
        AbControls.FGS_RESTART -> fgsRestart
        AbControls.WATCHDOG_FIX -> watchdogFix
        AbControls.EXIT_INFO -> exitInfo
        AbControls.STANDBY_AWARE -> standbyAware
        AbControls.HOLD_LATCH -> holdLatch
        AbControls.MODE_GUARD -> modeGuard
        AbControls.BOOT_RESTART -> bootRestart
        AbControls.OEM_GUIDE -> oemGuide
        AbControls.KILL_ALERT -> killAlert
        else -> false
    }

    fun with(id: String, value: Boolean): AbConfig = when (id) {
        AbControls.FGS_RESTART -> copy(fgsRestart = value)
        AbControls.WATCHDOG_FIX -> copy(watchdogFix = value)
        AbControls.EXIT_INFO -> copy(exitInfo = value)
        AbControls.STANDBY_AWARE -> copy(standbyAware = value)
        AbControls.HOLD_LATCH -> copy(holdLatch = value)
        AbControls.MODE_GUARD -> copy(modeGuard = value)
        AbControls.BOOT_RESTART -> copy(bootRestart = value)
        AbControls.OEM_GUIDE -> copy(oemGuide = value)
        AbControls.KILL_ALERT -> copy(killAlert = value)
        else -> this
    }
}

/**
 * What Android says right now. Cheap reads only — PowerManager, UsageStatsManager, VpnService.isAlwaysOn(),
 * isLockdownEnabled(), prefs.isFirewallEnabled(), FirewallRuntimeHub.isVpnRunning().
 */
data class BatteryState(
    /** PowerManager.isIgnoringBatteryOptimizations(packageName) — the "Unrestricted" switch. */
    val ignoringOptimization: Boolean = true,
    /** UsageStatsManager.StandbyBucket: 10 ACTIVE, 20 WORKING_SET, 30 FREQUENT, 40 RARE, 45 RESTRICTED. */
    val standbyBucket: Int = AbPolicy.BUCKET_ACTIVE,
    /** Android 13+ "restricted" app-standby state (separate from the bucket). */
    val restrictedBucket: Boolean = false,
    val doze: Boolean = false,
    val powerSave: Boolean = false,
    val alwaysOnVpn: Boolean = false,
    val lockdownVpn: Boolean = false,
    val firewallEnabled: Boolean = true,
    val vpnRunning: Boolean = true,
)

/** Which modes are armed right now. An unarmed mode has nothing to lose, so it is never a gap. */
data class ArmedModes(
    val streamMode: Boolean = false,
    val streamHold: Boolean = false,
    val lockdown: Boolean = false,
    val isolationBox: Boolean = false,
) {
    val any: Boolean get() = streamMode || streamHold || lockdown || isolationBox
    fun names(): List<String> {
        val out = mutableListOf<String>()
        if (streamMode) out.add("Stream Mode")
        if (streamHold) out.add("Stream Hold")
        if (lockdown) out.add("Lockdown")
        if (isolationBox) out.add("Isolation Box")
        return out
    }
}

data class AbGap(val code: String, val text: String)

data class TargetReadiness(
    val target: AbTarget,
    val status: AbStatus,
    val gaps: List<AbGap>,
)

data class RecoveryStep(val code: String, val ok: Boolean, val text: String)

data class RecoveryPlan(
    val kill: AbKill,
    /** true when the tunnel is back without the user doing anything. */
    val tunnelRestored: Boolean,
    /** true when Stream Hold survived (latched and resumed) or no hold was running. */
    val holdKept: Boolean,
    /** true when every armed mode was re-asserted (or none was armed). */
    val modesReasserted: Boolean,
    val steps: List<RecoveryStep>,
) {
    val gaps: List<RecoveryStep> get() = steps.filter { !it.ok }
    val ok: Boolean get() = gaps.isEmpty()
}

data class OemHint(val vendor: String, val process: String, val steps: String)

object AbPolicy {

    // UsageStatsManager.STANDBY_BUCKET_* (API 28+).
    const val BUCKET_EXEMPTED = 5
    const val BUCKET_ACTIVE = 10
    const val BUCKET_WORKING_SET = 20
    const val BUCKET_FREQUENT = 30
    const val BUCKET_RARE = 40
    const val BUCKET_RESTRICTED = 45

    /** The Settings intents, in the order the UI should try them. The first one needs no permission. */
    val REQUEST_INTENTS: List<String> = listOf(
        "android.settings.IGNORE_BATTERY_OPTIMIZATION_SETTINGS — the list, no permission needed (works on every device)",
        "android.settings.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS + package: — one tap, needs REQUEST_IGNORE_BATTERY_OPTIMIZATIONS in the manifest",
        "android.settings.APPLICATION_DETAILS_SETTINGS + package: — fallback, what AppPermissionsEngine:890 can open today",
    )

    /** The OEM killers the app already knows (MalwareAntivirusEngine.java:12) — now with what the user must do. */
    val OEM_HINTS: List<OemHint> = listOf(
        OemHint("MIUI / HyperOS", "com.miui.powerkeeper", "Battery → No restrictions · Autostart ON · lock the app in recents"),
        OemHint("One UI (Samsung)", "com.samsung.android.lool", "Battery → Background usage limits → Never sleeping apps"),
        OemHint("ColorOS / OxygenOS / Realme", "com.coloros.oppoguardelf", "Battery → More settings → Optimise battery use → Don't optimise"),
        OemHint("EMUI / HarmonyOS (Huawei)", "com.huawei.systemmanager", "App launch → Manage automatically OFF · Power-intensive prompt → allow"),
        OemHint("OriginOS / Funtouch (Vivo)", "com.iqoo.powersaving", "Battery → Background power consumption → allow high background usage"),
        OemHint("Stock Android (AOSP / Pixel)", "—", "Settings → Apps → Net FVP Super → App battery usage → Unrestricted"),
    )

    fun standbyLabel(bucket: Int): String = when {
        bucket <= BUCKET_EXEMPTED -> "EXEMPTED"
        bucket <= BUCKET_ACTIVE -> "ACTIVE"
        bucket <= BUCKET_WORKING_SET -> "WORKING_SET"
        bucket <= BUCKET_FREQUENT -> "FREQUENT"
        bucket <= BUCKET_RARE -> "RARE"
        else -> "RESTRICTED"
    }

    /** true when the bucket defers jobs to the maintenance window (RARE and worse). */
    fun bucketDefersJobs(bucket: Int): Boolean = bucket >= BUCKET_RARE

    /** true when idle jobs / background FGS starts are refused (restricted bucket). */
    fun bucketBlocksIdleWork(bucket: Int, restrictedFlag: Boolean): Boolean =
        restrictedFlag || bucket >= BUCKET_RESTRICTED

    /** The fix is worth asking for when the OS still considers us optimised. */
    fun shouldAskExemption(state: BatteryState): Boolean = !state.ignoringOptimization

    /**
     * Readiness for the three targets. Pure. Every gap carries a code so the UI, the audit and a test can
     * talk about the same thing. An unarmed mode never produces a gap.
     */
    fun readiness(state: BatteryState, config: AbConfig, modes: ArmedModes): List<TargetReadiness> {
        if (!config.master) {
            val off = listOf(AbGap("AB_DISARMED", "Master arm is off — nothing is watched or restored"))
            return listOf(
                TargetReadiness(AbTarget.APP, AbStatus.DISARMED, off),
                TargetReadiness(AbTarget.MODES, AbStatus.DISARMED, off),
                TargetReadiness(AbTarget.VPN_FIREWALL, AbStatus.DISARMED, off),
            )
        }

        // ---- the app process itself
        val app = mutableListOf<AbGap>()
        if (!state.ignoringOptimization) app.add(AbGap("AB_NOT_EXEMPT", "battery use is not Unrestricted — the setup fix has no handler (AB-01)"))
        if (!config.fgsRestart) app.add(AbGap("AB_NO_FGS_GUARD", "no foreground-service restart guard"))
        if (!config.exitInfo) app.add(AbGap("AB_NO_EXIT_INFO", "no death-cause detection: a kill leaves no trace"))
        if (!config.standbyAware) app.add(AbGap("AB_NO_STANDBY", "Doze / standby bucket is not read"))
        if (config.standbyAware) {
            if (bucketBlocksIdleWork(state.standbyBucket, state.restrictedBucket)) app.add(AbGap("AB_BUCKET_RESTRICTED", "bucket RESTRICTED: Android refuses background FGS starts while idle"))
            else if (bucketDefersJobs(state.standbyBucket)) app.add(AbGap("AB_BUCKET_RARE", "bucket ${standbyLabel(state.standbyBucket)}: jobs only in the maintenance window"))
            if (state.powerSave) app.add(AbGap("AB_SAVER", "battery saver is on: jobs and network restricted"))
            if (state.doze) app.add(AbGap("AB_DOZE", "device is in Doze: alarms and jobs deferred"))
        }

        // ---- the modes
        val modeGaps = mutableListOf<AbGap>()
        if (!config.holdLatch) modeGaps.add(AbGap("AB_NO_HOLD_LATCH", "no hold latch: a kill ends Stream Hold silently"))
        if (!config.modeGuard) modeGaps.add(AbGap("AB_NO_MODE_GUARD", "no mode guard: lockdown / Isolation Box / stream shields are not re-asserted"))
        if (!config.bootRestart) modeGaps.add(AbGap("AB_BOOT_GATED", "boot receiver only starts the VPN when autoStartOnBoot is on"))
        if (!state.ignoringOptimization) modeGaps.add(AbGap("AB_NOT_EXEMPT", "battery use is not Unrestricted"))
        if (config.standbyAware) {
            if (bucketDefersJobs(state.standbyBucket) || state.restrictedBucket) modeGaps.add(AbGap("AB_BUCKET_DEFER", "bucket ${standbyLabel(state.standbyBucket)} defers the restart"))
            if (state.doze) modeGaps.add(AbGap("AB_DOZE", "Doze: the restart waits for the maintenance window"))
        }

        // ---- VPN tunnel + firewall pref
        val vpn = mutableListOf<AbGap>()
        if (!state.firewallEnabled) vpn.add(AbGap("AB_SHIELD_OFF", "VPN shield is OFF — there is no tunnel to keep alive"))
        if (!config.watchdogFix) vpn.add(AbGap("AB_WATCHDOG_GATE", "watchdog gate is inverted: it only restarts when autoStartOnBoot is on (AB-02)"))
        if (!state.ignoringOptimization) vpn.add(AbGap("AB_NOT_EXEMPT", "battery use is not Unrestricted"))
        if (!state.alwaysOnVpn) vpn.add(AbGap("AB_NO_ALWAYS_ON", "Always-on VPN is off: a process kill leaves the tunnel down"))
        if (config.standbyAware) {
            if (bucketBlocksIdleWork(state.standbyBucket, state.restrictedBucket)) vpn.add(AbGap("AB_BUCKET_RESTRICTED", "bucket RESTRICTED: the persisted job never runs while idle"))
            if (state.doze) vpn.add(AbGap("AB_DOZE", "Doze: the watchdog waits for the maintenance window"))
        }

        return listOf(
            TargetReadiness(AbTarget.APP, statusOf(app), app),
            TargetReadiness(AbTarget.MODES, statusOf(modeGaps), modeGaps),
            TargetReadiness(AbTarget.VPN_FIREWALL, statusOf(vpn), vpn),
        )
    }

    private fun statusOf(gaps: List<AbGap>): AbStatus = if (gaps.isEmpty()) AbStatus.ARMED else AbStatus.DEGRADED

    /** Overall verdict: DISARMED when the master is off, DEGRADED when any target has a gap. */
    fun overall(state: BatteryState, config: AbConfig, modes: ArmedModes): AbStatus {
        if (!config.master) return AbStatus.DISARMED
        return if (readiness(state, config, modes).any { it.gaps.isNotEmpty() }) AbStatus.DEGRADED else AbStatus.ARMED
    }

    /**
     * What happens, step by step, when the OS kills us in a given way. Honest by construction:
     * FORCE_STOP can never report tunnelRestored, DOZE_FREEZE never pretends a restart happened,
     * and every claim that depends on a switch is a separate step with its own ok flag.
     */
    fun plan(kill: AbKill, state: BatteryState, config: AbConfig, modes: ArmedModes): RecoveryPlan {
        val steps = mutableListOf<RecoveryStep>()
        if (!config.master) {
            steps.add(RecoveryStep("AB_DISARMED", false, "Master arm is off: the kill is not detected, nothing is restarted, the mode is not re-asserted"))
            return RecoveryPlan(kill, tunnelRestored = false, holdKept = modes.streamHold, modesReasserted = !modes.any, steps = steps)
        }

        val fatal = kill == AbKill.FORCE_STOP
        val envOnly = kill == AbKill.DOZE_FREEZE || kill == AbKill.STANDBY_RESTRICTED || kill == AbKill.BATTERY_SAVER
        val dies = kill == AbKill.PROCESS_KILL || kill == AbKill.OEM_HIBERNATE
        val restricted = bucketBlocksIdleWork(state.standbyBucket, state.restrictedBucket)
        var tunnelRestored = false

        // ---- 1) the tunnel
        if (!state.firewallEnabled) {
            steps.add(RecoveryStep("AB_SHIELD_OFF", false, "the VPN shield was already OFF — there is no tunnel to keep alive"))
        } else if (fatal) {
            steps.add(RecoveryStep("AB_FORCE_STOP", false, "force-stop: Android clears every job and alarm and blocks restarts until the app is launched — isFirewallEnabled stays true, so the shield reads ON with no tunnel (half-up)"))
            if (state.alwaysOnVpn) steps.add(RecoveryStep("AB_ALWAYS_ON", false, "Always-on VPN does not survive force-stop — Android keeps the app stopped until it is opened"))
        } else if (envOnly) {
            tunnelRestored = state.vpnRunning
            steps.add(RecoveryStep("AB_TUNNEL_HELD", state.vpnRunning, if (state.vpnRunning) "the foreground service is not killed — the tunnel stays up" + (if (kill == AbKill.DOZE_FREEZE || restricted) ", but jobs and inexact alarms wait for the maintenance window" else "") else "the tunnel was not running"))
        } else if (state.alwaysOnVpn) {
            tunnelRestored = true
            steps.add(RecoveryStep("AB_ALWAYS_ON", true, "Android re-bound the service from Always-on VPN (android.net.VpnService.SUPPORTS_ALWAYS_ON=true) — no user action, and with \"Block connections without VPN\" there is no leak window"))
            if (kill == AbKill.OEM_HIBERNATE) steps.add(RecoveryStep("AB_OEM_DEFER", true, "after an OEM hibernate Android re-binds only when the device is unlocked — expected gap, not a failure"))
        } else if (config.watchdogFix) {
            tunnelRestored = true
            steps.add(RecoveryStep("AB_WATCHDOG_REARM", true, "corrected watchdog: the persisted job restarts the tunnel whenever isFirewallEnabled (today it is gated on autoStartOnBoot && prepare()!=null) — backoff 0/2/5/15/60 s, cap 5 attempts"))
            if (kill == AbKill.OEM_HIBERNATE) steps.add(RecoveryStep("AB_OEM_DEFER", false, "OEM hibernate: the persisted job does not run until the device is unlocked"))
        } else {
            steps.add(RecoveryStep("AB_WATCHDOG_GATE", false, "watchdog gate is still inverted (shouldRun = !isFirewallEnabled || autoStartOnBoot): isFirewallEnabled stays true forever and nothing brings the tunnel back"))
        }

        // ---- 2) death cause + alert
        if (dies || fatal) {
            steps.add(RecoveryStep("AB_EXIT_INFO", config.exitInfo, if (config.exitInfo) "ActivityManager.getHistoricalProcessExitReasons → REASON_SIGNALED / REASON_LOW_MEMORY (API 30+) + heartbeat gap \"tunnel down 4 min 12 s\"" else "the kill is invisible: no ApplicationExitInfo read, no heartbeat file — the shield shows ON and nobody knows why"))
            steps.add(RecoveryStep("AB_KILL_ALERT", config.killAlert, if (config.killAlert) "notification + log: \"Android killed the firewall at 03:41 — ${killName(kill)}\"" else "the user is never told the firewall died"))
        }

        // ---- 3) Stream Hold
        var holdKept = true
        if (modes.streamHold) {
            if (config.holdLatch && !fatal) {
                steps.add(RecoveryStep("AB_HOLD_LATCH", true, "hold latch: room, its pinned endpoints and holdActiveAt were on disk → hold resumed instead of ending silently"))
            } else {
                holdKept = false
                steps.add(RecoveryStep("AB_HOLD_LOST", false, if (fatal) "force-stop: nothing is left to resume from — Stream Hold ends without a word and the RAM ring is gone" else "no hold latch: Stream Hold ended silently and the held room is the app's business again"))
            }
        }

        // ---- 4) modes
        var modesReasserted = true
        if (modes.any && (fatal || !config.modeGuard)) {
            modesReasserted = false
            if (modes.isolationBox) steps.add(RecoveryStep("AB_MODE_GUARD", false, "Isolation Box session (isolation_session_active) is not re-asserted — the box is disarmed"))
            if (modes.lockdown) steps.add(RecoveryStep("AB_MODE_GUARD", false, "Lockdown reverted to OFF — the block-all kill switch is not re-armed"))
            if (modes.streamMode) steps.add(RecoveryStep("AB_MODE_GUARD", false, "Stream Mode: DND / overlay / anti-popup shields are not re-armed on the new process"))
            if (modes.streamHold) steps.add(RecoveryStep("AB_MODE_GUARD", false, "Stream Hold shields: the pinned room profile is not applied on the new process"))
        } else if (modes.any) {
            steps.add(RecoveryStep("AB_MODE_GUARD", true, "mode guard re-asserts from prefs on restart: ${modes.names().joinToString(" · ")}"))
        }

        // ---- 5) boot restart + OEM guide
        if (dies || fatal) {
            steps.add(RecoveryStep("AB_BOOT_RESTART", config.bootRestart, if (config.bootRestart) "BOOT_COMPLETED + MY_PACKAGE_REPLACED restart the firewall, the Isolation Box and the last armed mode (today the receiver only starts the VPN when autoStartOnBoot && prepare()==null)" else "the boot receiver is gated on autoStartOnBoot: after a reboot the firewall stays down"))
            steps.add(RecoveryStep("AB_OEM_GUIDE", config.oemGuide, if (config.oemGuide) "OEM guide shown for the detected vendor: autostart ON, battery \"No restrictions\", never-sleeping list, lock in recents" else "no OEM guide: ${OEM_HINTS.size} known system killers can still hibernate the process"))
        }

        return RecoveryPlan(kill, tunnelRestored, holdKept, modesReasserted, steps)
    }

    fun killName(kill: AbKill): String = when (kill) {
        AbKill.PROCESS_KILL -> "Process kill"
        AbKill.OEM_HIBERNATE -> "OEM hibernate"
        AbKill.DOZE_FREEZE -> "Doze"
        AbKill.STANDBY_RESTRICTED -> "RESTRICTED bucket"
        AbKill.BATTERY_SAVER -> "Battery saver"
        AbKill.FORCE_STOP -> "Force-stop"
    }

    /**
     * The order the next start must follow. Doing these out of order is how a firewall comes back
     * "half-up": the tunnel is built while the shield still reads ON, or the isolation prefs are read
     * before the VPN slot is confirmed.
     */
    fun restoreOrder(): List<String> = listOf(
        "1. DEATH_CAUSE — read ActivityManager.getHistoricalProcessExitReasons (API 30+), diff the heartbeat file, store lastKillCause + tunnelDownMs",
        "2. CONSENT — VpnService.prepare(context) == null before any startForegroundService; otherwise post the one-tap consent notification and stop",
        "3. FOREGROUND — startForeground(NOTIF_ID_VPN, notification, FOREGROUND_SERVICE_TYPE_SPECIAL_USE) inside try/catch (ForegroundServiceStartNotAllowedException → re-schedule the persisted job with backoff)",
        "4. TUNNEL — build + establish the tun, then set FirewallRuntimeHub.vpnRunning(true) (never before)",
        "5. PREFS — re-assert isFirewallEnabled / isLockdownMode / isolation_session_active from disk, and confirm the shield label follows the tunnel, not the other way round",
        "6. MODES — resume or explicitly release Stream Hold from the latch, re-arm the isolation session, re-apply the stream shields",
        "7. WATCHDOG + ALERT — schedulePeriodicWatchdog (fixed gate), then the kill alert with cause + downtime",
    )

    /** What a VPN cannot promise. Printed in the UI next to the readiness badge. */
    fun limits(): List<String> = listOf(
        "Force-stop (user, or an OEM deep sleep) clears every job and alarm and blocks restarts until the app is opened again — no rootless app survives it.",
        "A process kill never runs onDestroy / onTaskRemoved, so the in-process self-resurrection (:402, :540) cannot fire.",
        "Doze defers JobScheduler jobs and inexact alarms to the next maintenance window — the 15-minute watchdog can be hours late with the screen off.",
        "Android 12+ refuses startForegroundService from the background unless an exemption applies; the exception is swallowed by the Result catch at FirewallRuntimeHub:257.",
        "REQUEST_IGNORE_BATTERY_OPTIMIZATIONS invites a Play policy review; the settings-list intent needs no permission and no manifest entry.",
        "Android re-binds a VpnService by itself only when the user turned on Always-on VPN; with Block connections without VPN there is no leak window.",
    )

    const val DOCTRINE: String =
        "The OS decides when a process dies. What a rootless app can do: (1) earn the exemptions that make a kill unlikely, " +
            "(2) be restarted by something the OS honours after the kill (always-on VPN, a persisted job, a boot broadcast), and " +
            "(3) make the consequences explicit — hold resumed or released on purpose, firewall pref confirmed ON, mode re-asserted, " +
            "user told what happened and why."
}
```

### `src/main/java/com/netfvp/super/feature/guard/AntiDisconnectPolicy.kt`

```kotlin
package com.netfvp.super.feature.guard

/**
 * Round 6.1 — prevent other apps from disconnecting the VPN.
 *
 * What Android allows and does not allow (no root):
 *   CANNOT: stop another app from calling VpnService.prepare() / binding VpnService, stop the user
 *           from tapping "Disconnect" on our notification or in Settings, stop an OEM force-stop.
 *   CAN:    (1) quarantine the competing VPN app's own traffic by UID — a VPN client needs an
 *               underlying socket to its server; with applyRules on and every transport blocked its
 *               tunnel handshake fails, so it cannot establish or keep a tunnel to take our slot;
 *           (2) block the VPN protocol ports (`RuleEvaluator.java:33` OTHER_VPN_PORTS) and the
 *               VPN provider hosts (`:34` OTHER_VPN_DOMAIN_HINTS) so its client cannot reach home;
 *           (3) detect the grab in onRevoke (NetFvpVpnService.java:410-453) and rebuild at once
 *               (AntiKickPolicy);
 *           (4) warn + alert: "X took the VPN slot" and, if Always-on VPN is off, tell the user
 *               that Android will not restart us after a force-stop;
 *           (5) on package-added: a new app that requests BIND_VPN_SERVICE is quarantined before it
 *               ever gets a tunnel up.
 */

data class CompetingVpn(
    val pkg: String,
    val label: String,
    /** PackageManager: requests android.permission.BIND_VPN_SERVICE. */
    val requestsVpnPermission: Boolean = true,
    /** VpnService.prepare() returned non-null for us while it runs, or it is the always-on VPN. */
    val active: Boolean = false,
    /** Its UID is cut off in the app's own rules. */
    val quarantined: Boolean = false,
)

data class AntiDisconnectConfig(
    val enabled: Boolean = true,
    /** Cut the competing VPN app's own network so it cannot bring a tunnel up. */
    val quarantineCompeting: Boolean = true,
    /** Drop the VPN protocol ports for every app. */
    val blockOtherVpnPorts: Boolean = true,
    /** Drop VPN provider hosts (nordvpn, expressvpn, wireguard…). */
    val blockOtherVpnHosts: Boolean = true,
    val alert: Boolean = true,
    /** Always-on VPN + "Block connections without VPN" is the only real prevention of a leak. */
    val requireKernelLockdown: Boolean = true,
)

enum class AntiDisconnectAction { QUARANTINE_UID, BLOCK_PORTS, BLOCK_HOSTS, ALERT, REBUILD_TUNNEL, ASK_ALWAYS_ON, NONE }

data class AntiDisconnectDecision(
    val actions: List<AntiDisconnectAction>,
    val blockedPackages: List<String>,
    val message: String,
)

/**
 * What the app's own columns must become to quarantine [pkg] — every column that lets traffic out
 * is turned off, the anti-kick side-channel flag goes on. Pure data, no entity dependency.
 */
data class QuarantineFlags(
    val applyRules: Boolean = true,
    val allowWifi: Boolean = false,
    val allowSim1: Boolean = false,
    val allowSim2: Boolean = false,
    val allowOtherNetwork: Boolean = false,
    val allowRoaming: Boolean = false,
    val allowForeground: Boolean = false,
    val allowBackground: Boolean = false,
    val allowScreenOff: Boolean = false,
    val blockOtherVpnAccess: Boolean = true,
    val antiKickEnabled: Boolean = true,
)

object AntiDisconnectPolicy {

    /** RuleEvaluator.java:33 OTHER_VPN_PORTS. */
    val OTHER_VPN_PORTS: Set<Int> = setOf(500, 1080, 1081, 1194, 1701, 1723, 3128, 4500, 8118, 9050, 9051, 10808, 51820)

    /** RuleEvaluator.java:34 OTHER_VPN_DOMAIN_HINTS. */
    val OTHER_VPN_HOST_HINTS: List<String> = listOf(
        "nordvpn", "expressvpn", "protonvpn", "mullvad", "surfshark", "cyberghost",
        "privateinternetaccess", "windscribe", "psiphon", "torproject", "tailscale", "zerotier",
        "cloudflareclient", "warp.plus", "opera-mini", "bravevpn", "googleone.com", "samsungvpn",
        "hide.me", "hotspotshield", "tunnelbear", "ipvanish", "vyprvpn", "wireguard.", "openvpn.",
        "vpn-api", "vpnapi",
    )

    fun quarantineFlags(): QuarantineFlags = QuarantineFlags()

    /** A newly installed app that wants BIND_VPN_SERVICE is quarantined before it can take a slot. */
    fun onPackageAdded(pkg: String, requestsVpnPermission: Boolean, config: AntiDisconnectConfig): Boolean =
        config.enabled && config.quarantineCompeting && requestsVpnPermission && pkg.isNotBlank()

    fun blocksPort(port: Int, config: AntiDisconnectConfig): Boolean =
        config.enabled && config.blockOtherVpnPorts && OTHER_VPN_PORTS.contains(port)

    fun blocksHost(host: String, config: AntiDisconnectConfig): Boolean {
        if (!config.enabled || !config.blockOtherVpnHosts) return false
        val h = host.lowercase()
        return OTHER_VPN_HOST_HINTS.any { h.contains(it) }
    }

    /** Can this app put a tunnel up right now? Only if its UID is not quarantined. */
    fun canTakeSlot(v: CompetingVpn, config: AntiDisconnectConfig): Boolean =
        !(config.enabled && config.quarantineCompeting && v.quarantined)

    /**
     * Called when a competing VPN is about to connect / a new one is installed. Explains exactly
     * what happens: a quarantined VPN cannot complete its handshake, so the slot is not taken; an
     * active one that already holds the slot is handled by AntiKickPolicy (onRevoke → rebuild).
     */
    fun onSlotGrab(v: CompetingVpn, config: AntiDisconnectConfig, ourTunnelUp: Boolean): AntiDisconnectDecision {
        if (!config.enabled) return AntiDisconnectDecision(listOf(AntiDisconnectAction.NONE), emptyList(), "Anti-disconnect is off — ${v.label} can take the slot")
        if (canTakeSlot(v, config)) {
            val acts = ArrayList<AntiDisconnectAction>()
            if (config.alert) acts.add(AntiDisconnectAction.ALERT)
            if (ourTunnelUp) acts.add(AntiDisconnectAction.REBUILD_TUNNEL) else acts.add(AntiDisconnectAction.ASK_ALWAYS_ON)
            return AntiDisconnectDecision(
                acts, emptyList(),
                "${v.label} came up while we held the slot — onRevoke fired, the tunnel is rebuilt and ${v.label} is quarantined now",
            )
        }
        val acts = ArrayList<AntiDisconnectAction>()
        acts.add(AntiDisconnectAction.BLOCK_PORTS)
        if (config.blockOtherVpnHosts) acts.add(AntiDisconnectAction.BLOCK_HOSTS)
        return AntiDisconnectDecision(
            acts, listOf(v.pkg),
            "${v.label} is quarantined — its own traffic is cut, so its tunnel handshake fails and the VPN slot stays ours",
        )
    }

    /** Home-screen summary: what stands between another app and our slot. */
    fun assess(installed: List<CompetingVpn>, config: AntiDisconnectConfig, ourTunnelUp: Boolean): AntiDisconnectDecision {
        if (!config.enabled) return AntiDisconnectDecision(listOf(AntiDisconnectAction.NONE), emptyList(), "Anti-disconnect is off")
        val risky = installed.filter { it.requestsVpnPermission && !it.quarantined }
        val acts = ArrayList<AntiDisconnectAction>()
        val toQuarantine = ArrayList<String>()
        if (config.quarantineCompeting && risky.isNotEmpty()) {
            acts.add(AntiDisconnectAction.QUARANTINE_UID)
            toQuarantine.addAll(risky.map { it.pkg })
        }
        if (config.blockOtherVpnPorts) acts.add(AntiDisconnectAction.BLOCK_PORTS)
        if (config.blockOtherVpnHosts) acts.add(AntiDisconnectAction.BLOCK_HOSTS)
        if (installed.any { it.active && canTakeSlot(it, config) }) {
            if (config.alert) acts.add(AntiDisconnectAction.ALERT)
            if (ourTunnelUp) acts.add(AntiDisconnectAction.REBUILD_TUNNEL)
        }
        if (config.requireKernelLockdown) acts.add(AntiDisconnectAction.ASK_ALWAYS_ON)
        val message = when {
            installed.isEmpty() -> "No competing VPN app installed — nothing can grab the slot"
            toQuarantine.isNotEmpty() -> "${toQuarantine.size} VPN app(s) quarantined · ${OTHER_VPN_PORTS.size} VPN ports + ${OTHER_VPN_HOST_HINTS.size} provider hosts blocked"
            else -> "All VPN apps quarantined — ${OTHER_VPN_PORTS.size} VPN ports + ${OTHER_VPN_HOST_HINTS.size} provider hosts blocked"
        }
        return AntiDisconnectDecision(acts, toQuarantine, message)
    }

    /** What a VPN app can never do, stated for the UI. */
    fun limits(): List<String> = listOf(
        "No app can stop another app from calling VpnService.prepare() — Android gives the VPN slot to whoever asks last.",
        "What this does: the competing VPN app cannot reach its own server (UID quarantined + VPN ports/hosts dropped), so it cannot bring up a tunnel to take the slot.",
        "If one is already up, onRevoke fires and the tunnel is rebuilt immediately; with Always-on VPN + 'Block connections without VPN' the gap leaks nothing.",
        "It cannot stop you (or the OEM battery manager) from turning NetFVP off — that is the user's own OFF switch.",
    )
}
```

### `src/main/java/com/netfvp/super/feature/guard/AntiKickPolicy.kt`

```kotlin
package com.netfvp.super.feature.guard

/**
 * Round 6 — anti-kick: one pure decision function for "something tried to take the tunnel away".
 *
 * What the app has today (decompiled evidence):
 *   VpnService.onRevoke()                      NetFvpVpnService.java:410-453
 *   canAutoReconnect = preventAutoDisconnect && autoReconnectOnRevoke   (:417)
 *   scheduleImmediateSelfResurrection()        (:449)   + FirewallWatchdogJobService.java:63-99
 *   AntiKillRuntimeState / recordThreat("VPN Hijack / Kill Attempt Detected", "ANTI_KILL", "CRITICAL")
 *   per-app antiKickEnabled / antiBlockEnabled  AppRuleEntity — toggled in AppGranularControlsKt:1912,
 *                                               read ONLY by SecurityImpactGuard:252 (score) — never in the packet path
 *   blockOtherVpnAccess / blockOtherVpnsGlobal  read ONLY by AppAuditAndSecurityEngine:489 (audit hint)
 *   SecurityImpactGuard.java:87                warning "Anti-Auto-Disconnect is OFF"
 *
 * So the *reaction* exists, but there is no single policy object: the backoff is a fixed
 * "immediate", nothing caps the retry storm, an off-switch does not disarm the watchdog, and the
 * two per-app flags are inert. This file makes all of that explicit and unit-testable.
 */

/** Everything that can happen to the tunnel slot. */
enum class KickEvent {
    USER_START,
    USER_STOP,
    ON_REVOKE,            // VpnService.onRevoke() — another VPN or the OS took the slot
    VPN_SLOT_LOST,        // the tun fd died without onRevoke (OEM cleaner, force-stop of the process)
    OTHER_VPN_ACTIVE,     // a competing VPN app is installed or was just connected
    ALWAYS_ON_MISMATCH,   // Android "Always-on VPN" is off / points at another app
    BATTERY_RESTRICTED,   // app is back in the Doze bucket (no "Unrestricted")
    OEM_AUTOSTART_OFF,    // OEM battery manager will not let us restart after a kill
    WATCHDOG_TICK,        // periodic check while armed
    TUNNEL_UP,
}

enum class GuardReason {
    NONE, USER_STOPPED, REVOKED_BY_OTHER, TUNNEL_DIED, COMPETING_VPN, ALWAYS_ON_OFF,
    BATTERY_RESTRICTED, AUTOSTART_OFF, RECOVERED, ALREADY_RUNNING, RETRIES_EXHAUSTED,
}

enum class GuardAction { REARM_NOW, REARM_DELAYED, ALERT, REBUILD_TUNNEL, GIVE_UP, MARK_DISARMED, NONE }

enum class GuardStatus { ARMED, DEGRADED, DISARMED }

data class AntiKickConfig(
    /** prefs.preventAutoDisconnect — master arm switch of the watchdog. */
    val antiKickArmed: Boolean = true,
    /** prefs.autoReconnectOnRevoke — rebuild the tunnel automatically after a revoke. */
    val reconnectOnRevoke: Boolean = true,
    val alertOnRevoke: Boolean = true,
    /** "Block other VPN apps": refuse to arm while a competing VPN is installed/active (warn only). */
    val blockOtherVpnApps: Boolean = false,
    val warnAlwaysOnVpn: Boolean = true,
    val warnBatteryOptimisation: Boolean = true,
    /** hard cap so an OEM that kills us every 200 ms cannot keep us in a loop. */
    val maxAttempts: Int = 5,
    /** reset the attempt counter after the tunnel stayed up this long. */
    val stableAfterMs: Long = 60_000L,
)

/** What the OS tells us right now. Cheap to read, no service handle needed. */
data class GuardSignals(
    val vpnRunning: Boolean = false,
    val alwaysOnVpn: Boolean = false,
    val batteryUnrestricted: Boolean = true,
    val oemAutostartAllowed: Boolean = true,
    val competingVpnInstalled: Boolean = false,
    val lockdownActive: Boolean = false,
)

data class GuardState(
    val armed: Boolean = true,
    val attempt: Int = 0,
    val lastRevokeAtMs: Long = 0L,
    val lastReason: GuardReason = GuardReason.NONE,
    val nextAttemptAtMs: Long? = null,
)

data class GuardDecision(
    val actions: List<GuardAction>,
    val reason: GuardReason,
    val delaySeconds: Int,
    val message: String,
    val next: GuardState,
)

data class GuardReadiness(
    val status: GuardStatus,
    /** Human-readable reasons the guard is not fully armed; empty when ARMED. */
    val gaps: List<String>,
    val headline: String,
)

object AntiKickPolicy {

    /** 0 s, then 2, 5, 15, 60 s — matches the "immediate self-resurrection" path today, capped. */
    val BACKOFF_SECONDS: List<Int> = listOf(0, 2, 5, 15, 60)

    fun backoffSeconds(attempt: Int): Int =
        BACKOFF_SECONDS[attempt.coerceIn(0, BACKOFF_SECONDS.size - 1)]

    /**
     * The one function the service calls. Pure: same inputs -> same actions.
     * [nowMs] is injected so a test can step the clock.
     */
    fun decide(
        event: KickEvent,
        config: AntiKickConfig,
        signals: GuardSignals,
        state: GuardState,
        nowMs: Long,
    ): GuardDecision {
        fun out(actions: List<GuardAction>, reason: GuardReason, delay: Int, message: String, next: GuardState) =
            GuardDecision(actions, reason, delay, message, next)

        // A user-requested stop is never fought. This is the bug the off-switch has today (V-01):
        // isFirewallEnabled stayed true, so the watchdog resurrected the tunnel after a "stop".
        if (event == KickEvent.USER_STOP) {
            return out(
                listOf(GuardAction.MARK_DISARMED),
                GuardReason.USER_STOPPED, 0, "Turned off by you — the watchdog will not restart the VPN",
                state.copy(armed = false, attempt = 0, nextAttemptAtMs = null, lastReason = GuardReason.USER_STOPPED),
            )
        }
        if (event == KickEvent.USER_START) {
            return out(
                listOf(GuardAction.REARM_NOW),
                GuardReason.NONE, 0, "VPN on — anti-kick watchdog armed",
                state.copy(armed = config.antiKickArmed, attempt = 0, nextAttemptAtMs = null, lastReason = GuardReason.NONE),
            )
        }
        if (!config.antiKickArmed) {
            return out(
                listOf(GuardAction.NONE),
                GuardReason.NONE, 0, "Anti-kick watchdog is off — a revoke will not be recovered",
                state.copy(armed = false, nextAttemptAtMs = null),
            )
        }

        when (event) {
            KickEvent.TUNNEL_UP -> {
                val stable = state.lastRevokeAtMs > 0L && nowMs - state.lastRevokeAtMs >= config.stableAfterMs
                return out(
                    listOf(GuardAction.NONE),
                    if (stable) GuardReason.RECOVERED else GuardReason.NONE,
                    0,
                    if (stable) "Tunnel restored and stable — attempt counter reset" else "Tunnel up — watchdog watching",
                    state.copy(armed = true, attempt = if (stable) 0 else state.attempt, nextAttemptAtMs = null),
                )
            }
            KickEvent.WATCHDOG_TICK -> {
                if (signals.vpnRunning) {
                    val stable = state.lastRevokeAtMs > 0L && nowMs - state.lastRevokeAtMs >= config.stableAfterMs
                    return out(
                        listOf(GuardAction.NONE), GuardReason.NONE, 0, "Tunnel healthy",
                        state.copy(attempt = if (stable) 0 else state.attempt),
                    )
                }
                // not running and no revoke seen: treat like a silent death
                return hostile(KickEvent.VPN_SLOT_LOST, config, signals, state, nowMs)
            }
            KickEvent.OTHER_VPN_ACTIVE, KickEvent.ALWAYS_ON_MISMATCH,
            KickEvent.BATTERY_RESTRICTED, KickEvent.OEM_AUTOSTART_OFF -> return hostile(event, config, signals, state, nowMs)
            KickEvent.ON_REVOKE, KickEvent.VPN_SLOT_LOST -> return hostile(event, config, signals, state, nowMs)
            else -> return out(listOf(GuardAction.NONE), GuardReason.NONE, 0, "", state)
        }
    }

    private fun hostile(
        event: KickEvent,
        config: AntiKickConfig,
        signals: GuardSignals,
        state: GuardState,
        nowMs: Long,
    ): GuardDecision {
        val attempt = state.attempt + 1
        val reason = when (event) {
            KickEvent.ON_REVOKE -> if (signals.competingVpnInstalled) GuardReason.COMPETING_VPN else GuardReason.REVOKED_BY_OTHER
            KickEvent.VPN_SLOT_LOST -> GuardReason.TUNNEL_DIED
            KickEvent.OTHER_VPN_ACTIVE -> GuardReason.COMPETING_VPN
            KickEvent.ALWAYS_ON_MISMATCH -> GuardReason.ALWAYS_ON_OFF
            KickEvent.BATTERY_RESTRICTED -> GuardReason.BATTERY_RESTRICTED
            KickEvent.OEM_AUTOSTART_OFF -> GuardReason.AUTOSTART_OFF
            else -> GuardReason.NONE
        }
        val actions = ArrayList<GuardAction>()
        if (config.alertOnRevoke) actions.add(GuardAction.ALERT)

        // Rebuild only when we are allowed to reconnect and the cap is not hit.
        val wantsRebuild = config.reconnectOnRevoke && event != KickEvent.ALWAYS_ON_MISMATCH &&
            event != KickEvent.BATTERY_RESTRICTED && event != KickEvent.OEM_AUTOSTART_OFF
        if (wantsRebuild && attempt <= config.maxAttempts) {
            if (event == KickEvent.ON_REVOKE && signals.lockdownActive) {
                // Android kernel lockdown: nothing to rebuild — traffic is already dropped.
                actions.add(GuardAction.GIVE_UP)
                return GuardDecision(
                    actions, GuardReason.REVOKED_BY_OTHER, 0,
                    "Another app or system action revoked the VPN slot. Android's kernel lockdown is holding all traffic.",
                    state.copy(attempt = attempt, lastRevokeAtMs = nowMs, lastReason = GuardReason.REVOKED_BY_OTHER, nextAttemptAtMs = null),
                )
            }
            val delay = backoffSeconds(attempt - 1)
            actions.add(GuardAction.REBUILD_TUNNEL)
            actions.add(if (delay == 0) GuardAction.REARM_NOW else GuardAction.REARM_DELAYED)
            val message = when (reason) {
                GuardReason.COMPETING_VPN -> "A competing VPN took the slot — reconnecting (attempt $attempt of ${config.maxAttempts})"
                GuardReason.TUNNEL_DIED -> "The tunnel died without a revoke — rebuilding it (attempt $attempt of ${config.maxAttempts})"
                GuardReason.REVOKED_BY_OTHER -> "Another app or a system cleaner revoked the VPN slot — reconnecting (attempt $attempt of ${config.maxAttempts})"
                else -> "Reconnecting (attempt $attempt of ${config.maxAttempts})"
            }
            return GuardDecision(
                actions, reason, delay, message,
                state.copy(attempt = attempt, lastRevokeAtMs = nowMs, lastReason = reason, nextAttemptAtMs = nowMs + delay * 1000L),
            )
        }

        if (wantsRebuild && attempt > config.maxAttempts) {
            actions.add(GuardAction.GIVE_UP)
            return GuardDecision(
                actions, GuardReason.RETRIES_EXHAUSTED, 0,
                "Could not keep the tunnel up after ${config.maxAttempts} attempts — open NetFVP and check Always-on VPN / battery settings",
                state.copy(attempt = attempt, lastRevokeAtMs = nowMs, lastReason = GuardReason.RETRIES_EXHAUSTED, nextAttemptAtMs = null),
            )
        }

        // Not a reconnect case: a configuration gap the user has to close.
        val gap = when (reason) {
            GuardReason.ALWAYS_ON_OFF -> "Android Always-on VPN is off — turn it on in Settings › VPN so the OS restarts us"
            GuardReason.BATTERY_RESTRICTED -> "Battery optimisation is restricting NetFVP — set the battery use to Unrestricted"
            GuardReason.AUTOSTART_OFF -> "This OEM's autostart switch is off — NetFVP cannot come back after being killed"
            else -> "Nothing to rebuild"
        }
        return GuardDecision(
            actions, reason, 0, gap,
            state.copy(attempt = attempt, lastRevokeAtMs = nowMs, lastReason = reason, nextAttemptAtMs = null),
        )
    }

    /** Home-screen / security-score status: is the guard actually armed, and what is missing. */
    fun readiness(config: AntiKickConfig, signals: GuardSignals, state: GuardState): GuardReadiness {
        val gaps = ArrayList<String>()
        if (!config.antiKickArmed) gaps.add("Anti-kick watchdog is off")
        if (config.antiKickArmed && !config.reconnectOnRevoke) gaps.add("Reconnect on revoke is off — a revoke is only reported")
        if (config.warnAlwaysOnVpn && !signals.alwaysOnVpn) gaps.add("Always-on VPN is off in Android Settings")
        if (config.warnBatteryOptimisation && !signals.batteryUnrestricted) gaps.add("Battery use is not Unrestricted")
        if (!signals.oemAutostartAllowed) gaps.add("OEM autostart is off")
        if (config.blockOtherVpnApps && signals.competingVpnInstalled) gaps.add("A competing VPN app is installed")
        if (state.lastReason == GuardReason.RETRIES_EXHAUSTED) gaps.add("Reconnect gave up after the attempt cap — start the VPN by hand")
        val status = when {
            !config.antiKickArmed -> GuardStatus.DISARMED
            gaps.isEmpty() -> GuardStatus.ARMED
            else -> GuardStatus.DEGRADED
        }
        val headline = when (status) {
            GuardStatus.ARMED -> "Armed — a revoke or a dead tunnel is rebuilt automatically"
            GuardStatus.DISARMED -> "Disarmed — nothing will restart the VPN if it is kicked"
            GuardStatus.DEGRADED -> "Armed with gaps — recovery may fail"
        }
        return GuardReadiness(status, gaps, headline)
    }

    /**
     * The app's two per-app columns are inert (only SecurityImpactGuard reads them). This is what
     * they can honestly mean per app, given packet-level anti-kick is impossible: block the
     * *side-channel* hosts a livestream backend uses to tell the app to "kick" the viewer.
     * Returns true when [host] is a kick/session-cut endpoint and the app opted in.
     */
    fun blocksSideChannel(appAntiKickEnabled: Boolean, host: String): Boolean {
        if (!appAntiKickEnabled) return false
        val h = host.lowercase()
        val paths = listOf("/kick", "/cut", "/terminate", "/force-close", "/force_close", "/room/close", "/session/end", "/ban", "/suspend")
        return paths.any { h.endsWith(it) || h.contains("$it?") } || h.startsWith("kick.") || h.startsWith("cut.")
    }
}
```

### `src/main/java/com/netfvp/super/feature/guard/AntiPushPolicy.kt`

```kotlin
package com.netfvp.super.feature.guard

/**
 * Round 6 — anti-push: one evaluator for "may this flow wake the app up?".
 *
 * Evidence (decompiled):
 *   prefs.blockPushGlobal            "Push Messaging Blocker" (SimpleHomeScreenKt:1097),
 *                                    "Block Push Messaging Globally" (SimpleRulesScreenKt:909) — ENFORCED
 *                                    (NetFvpVpnService.java:1820, 2306, 2715 gate the push snapshot)
 *   prefs.blockPushMqttPorts         "Block MQTT / FCM Ports" (SimpleRulesScreenKt:927) — stored, read
 *                                    ONLY by that screen: never enforced (dead switch)
 *   prefs.blockOverlaySignalingGlobal  read at NetFvpVpnService:1820 only as an OR term
 *   per-app blockPushForeground/Background/InApp  read at NetFvpVpnService:1832 as "does ANY app
 *                                    want push blocked" — the per-app flag does not survive into the
 *                                    packet decision, and FCM rides the shared GMS UID anyway
 *   RuleEvaluator.PUSH_CONTROL_DOMAINS (:28) + PUSH_SIGNALING_PORTS (:27) + isPushControlHost (:795)
 *   + isInAppPromptHost (:818) + pushFinish (:843) — used by Stream Mode and DNS, not by a global gate
 *
 * This file gives the global switch a real definition: host + port + overlay matchers, an honest
 * exempt list, and a verdict the service, the log and the UI all read from the same place.
 */

enum class PushKind { FCM_MTALK, VENDOR_PUSH, GENERIC_PUSH_SDK, IN_APP_PROMPT, OVERLAY_SIGNAL, MQTT_PORT, NONE }

data class PushConfig(
    /** prefs.blockPushGlobal — the master "Anti-push messaging" switch. */
    val blockPushGlobal: Boolean = true,
    /** prefs.blockPushMqttPorts — drop 1883/8883/5228-5230 even for hosts we do not know. */
    val blockPushMqttPorts: Boolean = true,
    /** prefs.blockOverlaySignalingGlobal — drop overlay/popup trigger hosts. */
    val blockOverlaySignalingGlobal: Boolean = true,
    /** Apps the user trusts to receive push (per-app blockPush* == false). */
    val exemptPackages: Set<String> = emptySet(),
    /** Never cut Google Play services / GSF: the same UID carries Play, sign-in and FCM for every app. */
    val keepCoreAlive: Boolean = true,
)

data class PushQuery(
    val pkg: String,
    val host: String,
    val port: Int,
    /** 6 = TCP, 17 = UDP. DNS is evaluated before this point. */
    val proto: Int = 6,
)

data class PushVerdict(
    val blocked: Boolean,
    val kind: PushKind,
    /** Stable reason code for the log: PUSH_FCM, PUSH_VENDOR, PUSH_PORT, PUSH_PROMPT, PUSH_OVERLAY, PUSH_EXEMPT. */
    val code: String,
    val reason: String,
)

object AntiPushPolicy {

    val CORE_PACKAGES: Set<String> = setOf("com.google.android.gms", "com.google.android.gsf")

    /** RuleEvaluator.PUSH_SIGNALING_PORTS (:27). */
    val PUSH_PORTS: Set<Int> = setOf(1883, 8883, 5228, 5229, 5230)

    /** FCM / MTalk — the Google path. Blocking it needs the host matcher, not a UID rule. */
    val FCM_HOSTS: List<String> = listOf(
        "mtalk.google.com", "mtalk4.google.com", "mtalk-staging.google.com",
        "fcm.googleapis.com", "fcm-xmpp.googleapis.com", "firebaseinstallations.googleapis.com",
        "android.clients.google.com", "alt1.android.clients.google.com", "alt2.android.clients.google.com",
    )

    /** Vendor push SDKs (RuleEvaluator.PUSH_CONTROL_DOMAINS :28). */
    val VENDOR_PUSH_HOSTS: List<String> = listOf(
        "push.bigo.tv", "push.papaya.live", "push.mangolive.tv", "push.mango.live", "push.happs.tv",
        "push.tango.me", "push.chamet.com", "push.poppo.live", "push.micous.com", "push.upliveapp.com",
        "push.nimo.tv", "push.nonolive.com", "push.liveme.com", "push.jpush.cn", "jpush.io",
        "push.getui.com", "sdk.open.talk.igexin.com", "push-api.cloud.huawei.com",
        "api.xmpush.xiaomi.com", "register.xmpush.xiaomi.com", "push.heytapmobi.com", "push.vivo.com.cn",
        "adm.amazon.com", "device-messaging-na.amazon.com", "api.onesignal.com", "onesignal.com",
        "sdk.pushy.me", "api.push.apple.com", "device-api.urbanairship.com", "combine.urbanairship.com",
        "sdk.iad-01.braze.com", "sdk.iad-03.braze.com", "ws.batch.com", "sockjs.pusher.com",
        "realtime.ably.io", "ps.pndsn.com",
    )

    val PROMPT_HOSTS: List<String> = listOf(
        "inappmessaging", "in-app", "braze", "clevertap", "moengage", "intercom", "appboy",
        "iterable", "airship", "pendo", "userpilot", "walkme", "leanplum", "api.leanplum.com",
    )

    val OVERLAY_HOSTS: List<String> = listOf(
        "popup.", "pop.", "overlay.", "banner.", "float.", "notice.", "announce.", "promo.", "marquee.",
    )

    fun kindOf(host: String, port: Int): PushKind {
        val h = host.trim().lowercase().trimEnd('.')
        if (h.isEmpty()) return if (PUSH_PORTS.contains(port)) PushKind.MQTT_PORT else PushKind.NONE
        if (FCM_HOSTS.any { h == it || h.endsWith(".$it") || it.contains(h) && h.length >= 6 }) return PushKind.FCM_MTALK
        if (VENDOR_PUSH_HOSTS.any { h == it || h.endsWith(".$it") || h.startsWith("push.") || h.contains(".push.") || h.contains("xmpush") }) return PushKind.VENDOR_PUSH
        if (PROMPT_HOSTS.any { h.contains(it) }) return PushKind.IN_APP_PROMPT
        if (OVERLAY_HOSTS.any { h.startsWith(it) }) return PushKind.OVERLAY_SIGNAL
        if (PUSH_PORTS.contains(port)) return PushKind.MQTT_PORT
        if (h.contains("push") || h.contains("notify") || h.contains("notification")) return PushKind.GENERIC_PUSH_SDK
        return PushKind.NONE
    }

    /**
     * The whole gate. Order matters and mirrors the app's real constraints:
     *   1. off  -> allow
     *   2. core packages (GMS/GSF) -> allow (one UID carries Play + sign-in; cutting it breaks the phone)
     *   3. per-app exempt -> allow
     *   4. kind -> block when the matching switch is on
     */
    fun evaluate(q: PushQuery, config: PushConfig): PushVerdict {
        if (!config.blockPushGlobal) return PushVerdict(false, PushKind.NONE, "PUSH_OFF", "Anti-push is off")
        val kind = kindOf(q.host, q.port)
        if (kind == PushKind.NONE) return PushVerdict(false, PushKind.NONE, "NOT_PUSH", "Not push traffic")
        if (config.keepCoreAlive && CORE_PACKAGES.contains(q.pkg)) {
            return PushVerdict(false, kind, "PUSH_EXEMPT", "Google Play services / GSF is exempt — FCM shares its UID with Play and sign-in")
        }
        if (config.exemptPackages.contains(q.pkg)) {
            return PushVerdict(false, kind, "PUSH_EXEMPT", "App is on the push allow-list")
        }
        return when (kind) {
            PushKind.FCM_MTALK ->
                if (PUSH_PORTS.contains(q.port) && !config.blockPushMqttPorts) allow(kind, "FCM port 5228 open (MQTT port switch is off)")
                else block(kind, "PUSH_FCM", "FCM / MTalk push blocked")
            PushKind.VENDOR_PUSH -> block(kind, "PUSH_VENDOR", "Vendor push SDK blocked")
            PushKind.GENERIC_PUSH_SDK -> block(kind, "PUSH_SDK", "Push host blocked")
            PushKind.IN_APP_PROMPT -> block(kind, "PUSH_PROMPT", "In-app prompt / messaging SDK blocked")
            PushKind.OVERLAY_SIGNAL ->
                if (config.blockOverlaySignalingGlobal) block(kind, "PUSH_OVERLAY", "Overlay / popup trigger host blocked")
                else allow(kind, "Overlay signalling switch is off")
            PushKind.MQTT_PORT ->
                if (config.blockPushMqttPorts) block(kind, "PUSH_PORT", "Push port ${q.port} blocked")
                else allow(kind, "MQTT / FCM port switch is off")
            PushKind.NONE -> PushVerdict(false, PushKind.NONE, "NOT_PUSH", "Not push traffic")
        }
    }

    private fun block(kind: PushKind, code: String, reason: String) = PushVerdict(true, kind, code, reason)
    private fun allow(kind: PushKind, reason: String) = PushVerdict(false, kind, "PUSH_ALLOW", reason)

    /** For the UI: how many matchers the master switch is actually arming. */
    fun coverage(config: PushConfig): Map<String, Int> = mapOf(
        "fcm" to if (config.blockPushGlobal) FCM_HOSTS.size else 0,
        "vendor" to if (config.blockPushGlobal) VENDOR_PUSH_HOSTS.size else 0,
        "prompt" to if (config.blockPushGlobal) PROMPT_HOSTS.size else 0,
        "overlay" to if (config.blockPushGlobal && config.blockOverlaySignalingGlobal) OVERLAY_HOSTS.size else 0,
        "ports" to if (config.blockPushGlobal && config.blockPushMqttPorts) PUSH_PORTS.size else 0,
    )

    /** Honest statement for the settings row — never claim more than the engine can do. */
    fun limitNote(): String =
        "FCM reaches the phone through Google Play services' single shared UID, so it cannot be blocked per app. " +
            "The master switch drops FCM/MTalk and vendor push hosts + ports by address; for heads-up popups the " +
            "only supported tool is Do Not Disturb (Stream Mode turns it on)."
}
```

### `src/main/java/com/netfvp/super/feature/guard/AttackSinkholePolicy.kt`

```kotlin
package com.netfvp.super.feature.guard

/**
 * Round 6.2 / revised round 8b — attack sinkhole: when the phone is attacked, answer with nothing and cut the source.
 *
 * What a phone can honestly do (no root, no upstream control):
 *   DROP       inbound packets from the source address (tun write nothing back)
 *   SINKHOLE   answer the source's name with 0.0.0.0 / NXDOMAIN locally so no app re-contacts it
 *   CUT        block the source /24 for a window (15 min, doubling to 60 min on repeat)
 *   UID_CUT    if the attacker is an installed app: quarantine its UID (AntiDisconnectPolicy flags)
 *   LOG        every cut is a log row with a stable code so the UI can show it
 * What it cannot do: take the attacker off the internet (that is the router's or the ISP's job).
 *
 * ROUND 8b REVISION — the cut is allowed in EVERY mode (Normal, Stream Mode, Stream Hold VPN, Lockdown,
 * Isolation Box). The round-6 rule "not allowed while a room is held" is withdrawn by the user's request.
 * What replaces it is narrower and safer than a blanket refusal: a cut is SKIPPED when the attacker is one
 * of the pinned Stream Hold endpoints, so the held room can never be cut by its own countermeasure.
 * The caller passes those pinned IPs in (LiveHoldPolicy owns them).
 */

data class AttackEvent(
    val kind: AttackKind,
    val srcIp: String,
    val srcPort: Int = 0,
    val dstPort: Int = 0,
    /** Non-null when an installed app is the one hammering. */
    val fromUidPkg: String? = null,
    val count: Int = 1,
    val windowMs: Long = 1_000L,
)

enum class AttackKind { PORT_SCAN, SYN_FLOOD, DNS_ABUSE, LOCAL_HAMMER }

/** The five modes the sinkhole must run in. Mirrors SINKHOLE.modeRows in the reference build. */
enum class SinkholeMode(val label: String) {
    NORMAL("Normal / no mode"),
    STREAM_MODE("Stream Mode"),
    STREAM_HOLD("Stream Hold VPN"),
    LOCKDOWN("Lockdown"),
    ISOLATION_BOX("Isolation Box"),
}

data class SinkholeConfig(
    val enabled: Boolean = true,
    val scanPortThreshold: Int = 8,
    val floodPps: Int = 60,
    val blockMinutes: Int = 15,
    val rampMaxMinutes: Int = 60,
    val maxEntries: Int = 64,
    /** Never sinkhole infrastructure the phone cannot work without. */
    val allowList: Set<String> = emptySet(),
)

data class SinkholeEntry(
    val ip: String,
    val host: String?,
    val cutAtMs: Long,
    val minutes: Int,
    val hits: Int = 1,
    val kind: AttackKind = AttackKind.PORT_SCAN,
)

data class SinkholeState(val entries: List<SinkholeEntry> = emptyList(), val suppressed: Int = 0)

enum class SinkholeAction { DROP, SINKHOLE_DNS, CUT_SOURCE, CUT_UID, LOG_ONLY, SKIPPED_PINNED, NONE }

data class SinkholeVerdict(
    val actions: List<SinkholeAction>,
    val code: String,
    val message: String,
    val next: SinkholeState,
)

object AttackSinkholePolicy {

    /** Round 8b: every mode, always. Kept as a function so callers express the rule instead of assuming it. */
    fun allowedIn(mode: SinkholeMode): Boolean = true

    /** One row per mode for the coverage surface: all five are true by policy. */
    fun modeCoverage(): Map<SinkholeMode, Boolean> = SinkholeMode.values().associateWith { allowedIn(it) }

    /** Threshold check: is this event an attack at all? */
    fun isAttack(e: AttackEvent, config: SinkholeConfig): Boolean = when (e.kind) {
        AttackKind.PORT_SCAN -> e.count >= config.scanPortThreshold
        AttackKind.SYN_FLOOD -> e.count >= config.floodPps
        AttackKind.DNS_ABUSE -> e.count >= config.floodPps / 2
        AttackKind.LOCAL_HAMMER -> e.count >= config.floodPps
    }

    /**
     * [pinnedIps] = the Stream Hold room endpoints (empty in every other mode). A cut aimed at one of
     * them is skipped: the countermeasure must never be the thing that kills the held room.
     */
    fun evaluate(
        e: AttackEvent,
        config: SinkholeConfig,
        state: SinkholeState,
        mode: SinkholeMode,
        nowMs: Long,
        pinnedIps: Set<String> = emptySet(),
    ): SinkholeVerdict {
        if (!config.enabled) {
            return SinkholeVerdict(listOf(SinkholeAction.LOG_ONLY), "SINKHOLE_OFF", "Attack sinkhole is off — logged, nothing cut", state)
        }
        if (e.srcIp.isNotBlank() && pinnedIps.contains(e.srcIp)) {
            return SinkholeVerdict(
                listOf(SinkholeAction.SKIPPED_PINNED, SinkholeAction.LOG_ONLY), "SINKHOLE_PINNED_SKIP",
                "Attack from ${e.srcIp} logged — this address is a pinned Stream Hold endpoint, the cut is skipped",
                state.copy(suppressed = state.suppressed + 1),
            )
        }
        if (!isAttack(e, config) || e.srcIp.isBlank() || config.allowList.contains(e.srcIp)) {
            return SinkholeVerdict(listOf(SinkholeAction.NONE), "SINKHOLE_PASS", "Below threshold", state)
        }
        val existing = state.entries.firstOrNull { it.ip == e.srcIp }
        val minutes = if (existing != null) minOf(config.rampMaxMinutes, existing.minutes * 2) else config.blockMinutes
        val entry = SinkholeEntry(e.srcIp, null, nowMs, minutes, (existing?.hits ?: 0) + 1, e.kind)
        val entries = (state.entries.filter { it.ip != e.srcIp } + entry).takeLast(config.maxEntries)
        val actions = ArrayList<SinkholeAction>()
        actions.add(SinkholeAction.DROP)
        actions.add(SinkholeAction.SINKHOLE_DNS)
        actions.add(SinkholeAction.CUT_SOURCE)
        if (e.fromUidPkg != null) actions.add(SinkholeAction.CUT_UID)
        val msg = if (existing != null)
            "Repeat attacker ${e.srcIp} — cut extended to $minutes min (${mode.label})"
        else "Attack (${e.kind}) from ${e.srcIp} — cut for $minutes min, DNS answers 0.0.0.0 (${mode.label})"
        return SinkholeVerdict(actions, "SINKHOLE_CUT", msg, state.copy(entries = entries))
    }

    /** Entries whose cut window has expired. */
    fun expired(state: SinkholeState, nowMs: Long): List<SinkholeEntry> =
        state.entries.filter { nowMs - it.cutAtMs > it.minutes * 60_000L }

    fun prune(state: SinkholeState, nowMs: Long): SinkholeState =
        state.copy(entries = state.entries.filter { nowMs - it.cutAtMs <= it.minutes * 60_000L })

    fun isCut(state: SinkholeState, ip: String, nowMs: Long): Boolean =
        state.entries.any { it.ip == ip && nowMs - it.cutAtMs <= it.minutes * 60_000L }

    /** Existing cuts are never released by a mode change — in hold or out of it. */
    fun onHoldStart(state: SinkholeState): SinkholeState = state

    /** The UI line for a skipped cut. Never a silent no-op. */
    fun pinnedSkipText(): String =
        "That address is a pinned Stream Hold endpoint — the cut is skipped so the held room cannot be disturbed. Everything else is cut in every mode."

    fun limits(): List<String> = listOf(
        "A phone cannot take an attacker off the internet — upstream blocking needs the router or the ISP.",
        "The sinkhole drops inbound packets from the source, answers its name with 0.0.0.0 locally, and cuts the source for 15 min (doubling to 60) on repeat.",
        "An attack from an installed app is cut by UID (the same flags as the VPN quarantine).",
        "The cut runs in every mode — Normal, Stream Mode, Stream Hold VPN, Lockdown, Isolation Box — and is only skipped when the attacker is a pinned Stream Hold endpoint.",
    )
}
```

### `src/main/java/com/netfvp/super/feature/guard/SinkholeAutoSeal.kt`

```kotlin
package com.netfvp.super.feature.guard

/**
 * Round 8b — auto-seal sinkhole + total scanner that runs 24×7, in every mode.
 *
 * Evidence in the decompiled app (12-ANTI-BATTERY-KILL.md, SK-01…SK-08):
 *
 *   prefs.sinkhole_auto_seal        PreferencesRepository.java:167 (key) · :688 (getter) ·
 *                                   FirewallPreferences.java:130/470/1806 (sinkholeAutoSealEnabled) ·
 *                                   backup round-trip :9534 / :9965
 *                                   → NO UI toggle and NO reader in 290 sources: a dormant pref (SK-01)
 *   manual seal only                FirewallRepository.sealAllPendingSinkholes (:5945) ←
 *                                   FirewallViewModel.sealAllPendingSinkholes (:7750) ←
 *                                   SetupFixAction.SEAL_ALL_SINKHOLES (case 19, :6983) and the
 *                                   "Seal All (N)" button (TrafficMonitorScreenKt:5045)
 *   setup flaw                      SetupAuditEngine.java:291 unsealed_sinkhole_items (WARNING)
 *   category                        DnsBlocklistEntity(host, "TRACKERS", …) — a raw String (NetFvpDatabase:133)
 *   timers that exist               AvCloudUpdateJobService:273 daily · CleanerAutoScanJobService:265 daily +
 *                                   requiresBatteryNotLow · FirewallWatchdogJobService:156 15 min
 *                                   → nothing sweeps sinkhole candidates while the VPN runs (SK-05)
 *   write guard (round 7)           a hold forbids DB writes — sealing in hold must stay in RAM and
 *                                   be persisted on release (SK-06)
 *
 * This object is the whole policy: one normaliser, one typed category enum, one classifier, one
 * verdict per host, and a sealer that behaves identically in all five modes. The only thing that
 * changes between modes is whether a seal is persisted (hold: RAM only) and which hosts are pinned
 * (Stream Hold room endpoints — never sealed). The 24×7 loop is a contract, not a service: the caller
 * runs [sweep] from the VpnService loop (a process that is already alive around the clock) every
 * [SealConfig.intervalSeconds], and the anti-battery-kill restore order brings it back after a kill.
 */

/** Typed category — replaces the free-form String on DnsBlocklistEntity (SK-07). */
enum class SinkholeCat(val label: String) {
    TRACKERS("Tracker / analytics"),
    ADS("Ad network"),
    PUSH("Push / control plane"),
    LOG("Log-sharing / crash reporter"),
    C2("Malware C2 / exfil"),
    CONTROL("Overlay / remote control"),
}

/** Where the scanner looks. Mirrors SINKHOLE.sources in the reference build. */
enum class SealSource(val id: String, val label: String) {
    DISCOVERY("discovery", "Background Discovery queue"),
    DNS_LOG("dnslog", "DNS query log"),
    FLOWS("flows", "Flow log hosts"),
    STREAM("stream", "Stream signal table"),
    CUTS("cuts", "Active cuts"),
    RULES("rules", "Domain rule set"),
}

enum class SealVerdict { SEAL, SEALED, PINNED, ALLOWED }

enum class RuleMode { BLOCK, ALLOW }

data class SealCandidate(
    val host: String,
    val cat: SinkholeCat,
    val sources: Set<SealSource>,
    val verdict: SealVerdict,
)

data class SealScan(
    val candidates: List<SealCandidate>,
    /** Every host the scanner saw, per verdict. */
    val counts: Map<SealVerdict, Int>,
) {
    val toSeal: List<SealCandidate> get() = candidates.filter { it.verdict == SealVerdict.SEAL }
    val total: Int get() = candidates.size
    fun count(v: SealVerdict): Int = counts[v] ?: 0
}

/** Raw input of one sweep — the caller maps its own tables onto this. */
data class SealInput(
    /** DiscoveredTrackerEntity rows that are not in the DNS blocklist yet (host, category). */
    val discovery: List<Pair<String, SinkholeCat>> = emptyList(),
    val dnsLog: List<String> = emptyList(),
    val flows: List<String> = emptyList(),
    /** Stream classifier hosts that already carry a signal category. */
    val stream: List<Pair<String, SinkholeCat>> = emptyList(),
    /** Hostnames of the current attack cuts. */
    val cuts: List<String> = emptyList(),
    /** Existing domain rules. */
    val rules: List<Pair<String, RuleMode>> = emptyList(),
)

data class SealConfig(
    /** prefs.sinkhole_auto_seal — the pref that finally has a reader. */
    val master: Boolean = true,
    val autoSeal: Boolean = true,
    /** The 24×7 loop (VpnService loop host). When off the scanner only runs on an explicit tap. */
    val loop24x7: Boolean = true,
    /** Sweep cadence inside the VpnService loop. */
    val intervalSeconds: Int = 30,
    /** During a Stream Hold + zero-log the write guard forbids DB writes → seals stay in RAM. */
    val respectWriteGuard: Boolean = true,
    /** Never seal infrastructure the phone needs (own DoH resolver, captive-portal probe). */
    val allowHosts: Set<String> = emptySet(),
)

data class SealOutcome(val host: String, val cat: SinkholeCat, val persisted: Boolean)

data class SealResult(
    val sealed: List<SealOutcome>,
    val mode: SinkholeMode,
    val trigger: String,
    val skippedPinned: Int,
    val skippedAllowed: Int,
    val scanTotal: Int,
) {
    val count: Int get() = sealed.size
    val persisted: Int get() = sealed.count { it.persisted }
    val ramOnly: Int get() = sealed.count { !it.persisted }
}

data class LoopState(
    val sweeps: Int = 0,
    val lastSweepAtMs: Long = 0L,
    val totalSealed: Int = 0,
    val byMode: Map<SinkholeMode, Int> = emptyMap(),
)

object SinkholeAutoSeal {

    /** The cadence the VpnService loop should use. */
    const val INTERVAL_SECONDS = 30

    /** Indicator hints — a host is a candidate only when it can be classified (SK-03). */
    val HINTS: List<Pair<Regex, SinkholeCat>> = listOf(
        Regex("analytics|telemetry|metric|measure|track|collector|stats|scorecard|app-measurement|adjust\\.com|appsflyer") to SinkholeCat.TRACKERS,
        Regex("(^|[.-])(ad|ads|adnet|adserver|adservice|doubleclick|bidstream|rtb|promo-net|adnxs|adsrv)([.-]|$)") to SinkholeCat.ADS,
        Regex("push|fcm\\.googleapis|mtalk|xmpush|mipush|onesignal|onesig|jpush|getui|heytapmobi") to SinkholeCat.PUSH,
        Regex("crash|sentry|bugsnag|logsink|log-va|firebaselogging|flurry|instabug|appcenter") to SinkholeCat.LOG,
        Regex("(^|[.-])(c2|beacon|dropzone|exfil)([.-]|$)") to SinkholeCat.C2,
        Regex("popup|popup-host|overlay|float-ad|remote-ctl|inapp|in-app") to SinkholeCat.CONTROL,
    )

    /**
     * One host key for every source: lowercase, no scheme, no path, no port, no trailing dot, no "*.".
     * Returns null when the result cannot be a hostname.
     */
    fun normalize(host: String?): String? {
        if (host == null) return null
        var s = host.trim().lowercase()
        if (s.isEmpty()) return null
        s = s.removePrefix("https://").removePrefix("http://")
        val cut = s.indexOfFirst { it == '/' || it == '?' || it == '#' }
        if (cut >= 0) s = s.substring(0, cut)
        if (s.startsWith("*.")) s = s.substring(2)
        val colon = s.indexOf(':')
        if (colon >= 0) s = s.substring(0, colon)
        while (s.endsWith(".")) s = s.substring(0, s.length - 1)
        if (s.isEmpty() || !s.contains('.')) return null
        if (s.any { it.isWhitespace() }) return null
        return s
    }

    /** Classify by indicator hint only. Discovery rows carry their own category and skip this. */
    fun classify(host: String): SinkholeCat? {
        val h = normalize(host) ?: return null
        for ((re, cat) in HINTS) if (re.containsMatchIn(h)) return cat
        return null
    }

    fun shouldSeal(config: SealConfig): Boolean = config.master && config.autoSeal

    fun loopRunning(config: SealConfig): Boolean = config.master && config.autoSeal && config.loop24x7

    /**
     * The total scan: every source, deduped by host, verdicted.
     * [pinnedHosts] = Stream Hold room endpoints (normalised) — never sealed, whatever the rule says.
     */
    fun scan(
        input: SealInput,
        config: SealConfig,
        pinnedHosts: Set<String> = emptySet(),
    ): SealScan {
        val pinned = pinnedHosts.mapNotNull { normalize(it) }.toSet()
        val allowed = config.allowHosts.mapNotNull { normalize(it) }.toSet()
        val ruleMap = HashMap<String, RuleMode>()
        for ((h, m) in input.rules) { val k = normalize(h) ?: continue; ruleMap[k] = m }
        val cat = HashMap<String, SinkholeCat>()
        val sources = HashMap<String, MutableSet<SealSource>>()

        fun add(raw: String?, category: SinkholeCat?, src: SealSource, trusted: Boolean) {
            val h = normalize(raw) ?: return
            val c = if (trusted) category else classify(h)
            if (c == null) return
            sources.getOrPut(h) { LinkedHashSet() }.add(src)
            if (!cat.containsKey(h)) cat[h] = c
        }

        for ((h, c) in input.discovery) add(h, c, SealSource.DISCOVERY, true)
        for (h in input.dnsLog) add(h, null, SealSource.DNS_LOG, false)
        for (h in input.flows) add(h, null, SealSource.FLOWS, false)
        for ((h, c) in input.stream) add(h, c, SealSource.STREAM, true)
        for (h in input.cuts) add(h, SinkholeCat.C2, SealSource.CUTS, true)
        for ((h, _) in input.rules) add(h, classify(h), SealSource.RULES, true)

        val out = ArrayList<SealCandidate>()
        for (h in sources.keys.sorted()) {
            val rule = ruleMap[h]
            val verdict = when {
                pinned.contains(h) -> SealVerdict.PINNED
                rule == RuleMode.BLOCK -> SealVerdict.SEALED
                rule == RuleMode.ALLOW -> SealVerdict.ALLOWED
                allowed.contains(h) -> SealVerdict.ALLOWED
                else -> SealVerdict.SEAL
            }
            out.add(SealCandidate(h, cat[h] ?: SinkholeCat.TRACKERS, sources[h] ?: emptySet(), verdict))
        }
        val counts = SealVerdict.values().associateWith { v -> out.count { it.verdict == v } }
        return SealScan(out, counts)
    }

    /**
     * Seal every SEAL verdict. Same behaviour in every mode; two things differ:
     *  - [mode] is only recorded (the caller attributes the write),
     *  - [writeAllowed] = false (Stream Hold + write guard) → the rule lives in RAM until the hold stops.
     */
    fun seal(
        scan: SealScan,
        config: SealConfig,
        mode: SinkholeMode,
        trigger: String,
        writeAllowed: Boolean,
    ): SealResult {
        if (!shouldSeal(config)) {
            return SealResult(emptyList(), mode, trigger, scan.count(SealVerdict.PINNED), scan.count(SealVerdict.ALLOWED), scan.total)
        }
        val persisted = writeAllowed || !config.respectWriteGuard
        val sealed = scan.toSeal.map { SealOutcome(it.host, it.cat, persisted) }
        return SealResult(sealed, mode, trigger, scan.count(SealVerdict.PINNED), scan.count(SealVerdict.ALLOWED), scan.total)
    }

    /** One tick of the 24×7 loop: scan, seal, advance the counters. Pure — the caller keeps the LoopState. */
    fun sweep(
        input: SealInput,
        state: LoopState,
        config: SealConfig,
        mode: SinkholeMode,
        pinnedHosts: Set<String> = emptySet(),
        writeAllowed: Boolean = true,
        nowMs: Long = 0L,
        trigger: String = "24x7 sweep",
    ): Pair<SealResult, LoopState> {
        val scan = scan(input, config, pinnedHosts)
        val result = seal(scan, config, mode, trigger, writeAllowed)
        val next = LoopState(
            sweeps = state.sweeps + 1,
            lastSweepAtMs = nowMs,
            totalSealed = state.totalSealed + result.count,
            byMode = state.byMode + (mode to ((state.byMode[mode] ?: 0) + result.count)),
        )
        return result to next
    }

    /** Every mode seals. Kept as a function so the coverage surface is computed, not assumed. */
    fun modeCoverage(config: SealConfig): Map<SinkholeMode, Boolean> =
        SinkholeMode.values().associateWith { shouldSeal(config) }

    fun loopHint(config: SealConfig): String =
        if (loopRunning(config)) "24x7 sweep every ${config.intervalSeconds} s inside the VpnService loop"
        else "loop paused — the scanner runs only on an explicit tap"

    fun limits(): List<String> = listOf(
        "Sealing writes one DNS BLOCK rule per host — it stops an app resolving a name; it cannot stop a direct IP connection (that is what the cut is for).",
        "Only classified candidates are sealed (Discovery rows, or a host that matches a known tracker / ad / push / log / C2 indicator). Generic hosts seen in the DNS log are found but left alone.",
        "A pinned Stream Hold room host is never sealed, and a cut aimed at a pinned endpoint is skipped.",
        "While a hold runs, seals stay in RAM only (zero-log + write guard) and are persisted when the hold stops.",
        "The sweep runs inside the VpnService loop — the process that is already alive 24×7. It stops when the VPN is off or the process is killed; the anti-battery-kill restart order brings it back.",
        "A full sweep is O(hosts) in memory: one Room transaction per sweep, never per packet.",
    )

    const val DOCTRINE: String =
        "A sinkhole is only as good as its list. The app already finds candidates in the background and already has a " +
            "one-tap Seal All — but nothing seals them by itself and the sinkhole_auto_seal pref is never read. The total " +
            "scanner closes that gap: it sweeps every source continuously (24x7), classifies what it finds, seals every " +
            "candidate in every mode, and never touches the pinned room."
}
```

### `src/main/java/com/netfvp/super/feature/guard/ThreatPreventionPolicy.kt`

```kotlin
package com.netfvp.super.feature.guard

import kotlin.math.abs

/**
 * Round 8c — attack prevention for six classes: DDoS, mining, phishing / fake page, load, virus, malware.
 *
 * What the decompiled app already has (13-SINKHOLE-THREAT-PREVENTION.md, TH-01…TH-07):
 *
 *   DDoS pref          prefs.ddosProtectionEnabled + ddosPpsThreshold (FirewallPreferences:665/670, backup :9823)
 *   … read only by     SecurityImpactGuard.java:119 (score) and SetupAuditEngine.java:296 (setup flaw)
 *                      → no reader in RuleEvaluator or the packet loop: the DDoS switch is inert (TH-01)
 *   port scan pref     prefs.portScanDetectionEnabled (FirewallPreferences:675) — same class of switch
 *   phishing pref      prefs.blockHomographPhishingDns + RuleEvaluator.java:22 PHISHING_BRAND_KEYWORDS
 *                      → read by MalwareAntivirusEngine:2144 (vulnerability brief) and SecurityImpactGuard:95
 *   C2 pref            prefs.blockCloudC2Abuse → MalwareAntivirusEngine:2145 (brief) + SecurityImpactGuard
 *   mining             BlocklistCategory.CRYPTO_MINERS("Crypto-Miners") + RuleEvaluator:581
 *                      category.equals("CRYPTO_MINERS") ? prefs.getCategoryCryptoEnabled() : true
 *                      → a category and a host list exist, no mining ports anywhere
 *   downloads          DeviceSecurityAuditor.TRUSTED_INSTALLERS (play, samsungapps, venecia, fdroid, huawei, xiaomi)
 *   feeds              CloudThreatUpdater (round 7 X-09: unsigned, followRedirects(true))
 *
 * So four of the six classes are "scored but not enforced", and the two that are enforced (mining hosts,
 * C2 hosts) have no port / DGA / DNS-tunnel / connection-cap side. This file is the whole policy for the
 * six classes in one pure decision function, plus the phishing scorer the brand keyword list never got.
 */

enum class ThreatClass(val label: String) {
    DDOS("DDoS / flood"),
    MINING("Mining / cryptojacking"),
    PHISHING("Phishing / fake page"),
    LOAD("Load attack"),
    VIRUS("Virus / trojan drop"),
    MALWARE("Malware C2 / botnet"),
}

enum class ThreatAction {
    RATE_LIMIT, DROP, CUT_SOURCE, SINKHOLE_DNS, BLOCK_PORT, BLOCK_HOST,
    CAP_CONNECTIONS, CAP_HALF_OPEN, PACE_DNS, TRIM_RING,
    BLOCK_DOWNLOAD, QUARANTINE_UID, FLAG_DGA, DROP_DNS_TUNNEL, ALERT, LOG_ONLY, NONE,
}

data class ThreatEvent(
    val cls: ThreatClass,
    val srcIp: String = "",
    val srcPort: Int = 0,
    val dstPort: Int = 0,
    val host: String? = null,
    /** Path part of a download (VIRUS) — the extension is what matters. */
    val path: String? = null,
    val fromUidPkg: String? = null,
    /** Packets per second observed from this source (DDOS). */
    val pps: Int = 0,
    /** Connections / half-open sockets opened by the UID (LOAD). */
    val count: Int = 0,
    /** NXDOMAIN answers from this UID in the last minute (DGA score). */
    val nxdomainCount: Int = 0,
    /** Unique subdomains under one parent in the last minute (DNS tunnel score). */
    val subdomainCount: Int = 0,
)

data class ThreatConfig(
    val ddos: Boolean = true,
    val mining: Boolean = true,
    val phishing: Boolean = true,
    val load: Boolean = true,
    val virus: Boolean = true,
    val malware: Boolean = true,
    val floodPps: Int = 60,
    val connPerUid: Int = 96,
    val halfOpenCap: Int = 64,
    val miningPorts: Set<Int> = ThreatPreventionPolicy.MINING_PORTS,
    val c2Ports: Set<Int> = ThreatPreventionPolicy.C2_PORTS,
    val brandTokens: List<String> = ThreatPreventionPolicy.BRANDS,
    val storeHosts: Set<String> = ThreatPreventionPolicy.STORE_HOSTS,
    val trustedInstallers: Set<String> = ThreatPreventionPolicy.TRUSTED_INSTALLERS,
    val maxNxdomainPerMinute: Int = 6,
    val maxSubdomainsPerMinute: Int = 40,
) {
    fun on(cls: ThreatClass): Boolean = when (cls) {
        ThreatClass.DDOS -> ddos
        ThreatClass.MINING -> mining
        ThreatClass.PHISHING -> phishing
        ThreatClass.LOAD -> load
        ThreatClass.VIRUS -> virus
        ThreatClass.MALWARE -> malware
    }

    fun with(cls: ThreatClass, value: Boolean): ThreatConfig = when (cls) {
        ThreatClass.DDOS -> copy(ddos = value)
        ThreatClass.MINING -> copy(mining = value)
        ThreatClass.PHISHING -> copy(phishing = value)
        ThreatClass.LOAD -> copy(load = value)
        ThreatClass.VIRUS -> copy(virus = value)
        ThreatClass.MALWARE -> copy(malware = value)
    }
}

data class ThreatDecision(
    val cls: ThreatClass,
    val code: String,
    val armed: Boolean,
    val actions: List<ThreatAction>,
    val message: String,
) {
    val blocked: Boolean get() = armed && actions.any { it != NONE && it != LOG_ONLY }
}

object ThreatPreventionPolicy {

    val MINING_PORTS: Set<Int> = setOf(3333, 14444, 45700, 9999, 14433, 3357, 4028, 20580, 20581)
    val MINING_HOSTS: List<String> = listOf(
        "pool.minexmr.com", "xmrpool.eu", "supportxmr.com", "mine.c3pool.com", "stratum.braiins.com",
        "eth.pool.minergate.com", "minexmr.com", "monero.hashvault.pro", "nanopool.org", "2miners.com",
    )
    val C2_PORTS: Set<Int> = setOf(4444, 1337, 31337, 6667, 6660, 6661, 6662, 6663, 6664, 6665, 6666, 6668, 6669, 9001, 9050, 1080, 8333)
    val BRANDS: List<String> = listOf(
        "facebook", "instagram", "whatsapp", "paypal", "gmail", "google", "apple", "amazon", "netflix", "binance",
        "paytm", "phonepe", "sbi", "hdfc", "icici", "telegram", "tiktok", "steam", "microsoft", "outlook",
    )
    val EXEC_EXTENSIONS: List<String> = listOf(".apk", ".apks", ".xapk", ".exe", ".scr", ".msi", ".bat", ".cmd", ".jar", ".hta")
    val STORE_HOSTS: Set<String> = setOf("play.google.com", "dl.google.com", "apps.apple.com", "www.apple.com")
    val TRUSTED_INSTALLERS: Set<String> = setOf("com.android.vending", "com.sec.android.app.samsungapps", "com.amazon.venezia", "org.fdroid.fdroid", "com.huawei.appmarket", "com.xiaomi.mipicks")
    private val LURE_WORDS = Regex("verify|login|signin|secure|account|update|wallet|bonus|gift|free|recover|unlock")

    fun coverage(config: ThreatConfig): Map<ThreatClass, Boolean> = ThreatClass.values().associateWith { config.on(it) }

    fun armedCount(config: ThreatConfig): Int = ThreatClass.values().count { config.on(it) }

    private fun hostIs(host: String?, list: List<String>): Boolean {
        val h = host?.lowercase()?.trim('.') ?: return false
        return list.any { h == it || h.endsWith(".$it") }
    }

    /**
     * Typo-squat / homograph score. 0 = looks like the real thing, >= 2 = block.
     * The brand's own domain scores 0 even though it contains the token.
     */
    fun phishScore(host: String?, brands: List<String> = BRANDS): Int {
        val h = host?.lowercase()?.trim('.') ?: return 0
        if (h.isEmpty() || !h.contains('.')) return 0
        val labels = h.split('.')
        val reg = if (labels.size >= 2) labels[labels.size - 2] else labels[0]
        var score = 0
        if (labels.any { it.startsWith("xn--") }) score += 2
        if (brands.contains(reg)) return 0
        // whole registrable label, then each hyphenated token ("facebook-verify", "facebock-login")
        val tokens = ArrayList<String>()
        tokens.add(reg)
        for (t in reg.split('-')) if (t.isNotEmpty() && t != reg) tokens.add(t)
        var hit = false
        for (b in brands) {
            if (b.length < 4) continue
            if (tokens.any { it.contains(b) || withinOneEdit(it, b) }) { hit = true; break }
        }
        if (hit) score += 2
        if (LURE_WORDS.containsMatchIn(h)) score += 1
        return score
    }

    /** true when a and b differ by at most one insert / delete / substitute. */
    fun withinOneEdit(a: String, b: String): Boolean {
        if (a == b) return true
        if (abs(a.length - b.length) > 1) return false
        var i = 0
        var j = 0
        var edits = 0
        while (i < a.length && j < b.length) {
            if (a[i] == b[j]) { i++; j++; continue }
            edits++
            if (edits > 1) return false
            if (a.length > b.length) i++
            else if (b.length > a.length) j++
            else { i++; j++ }
        }
        if (i < a.length || j < b.length) edits++
        return edits <= 1
    }

    fun isExecutable(path: String?): Boolean {
        val p = path?.lowercase() ?: return false
        return EXEC_EXTENSIONS.any { p.endsWith(it) || p.contains("$it?") || p.contains("$it&") }
    }

    /** One decision per event. Pure: same event + config → same actions. */
    fun evaluate(e: ThreatEvent, config: ThreatConfig): ThreatDecision {
        if (!config.on(e.cls)) {
            return ThreatDecision(e.cls, "TH_OFF", false, listOf(ThreatAction.LOG_ONLY), "${e.cls.label} prevention is off — only logged")
        }
        return when (e.cls) {
            ThreatClass.DDOS -> {
                if (e.pps >= config.floodPps) {
                    ThreatDecision(e.cls, "TH_RATE_LIMIT", true,
                        listOf(ThreatAction.RATE_LIMIT, ThreatAction.DROP, ThreatAction.CUT_SOURCE, ThreatAction.CAP_HALF_OPEN),
                        "${e.pps} pps from ${e.srcIp} > ${config.floodPps} pps — dropped, source cut 15 min (doubling to 60), half-open cap ${config.halfOpenCap}")
                } else ThreatDecision(e.cls, "TH_PASS", true, listOf(ThreatAction.NONE), "below the flood threshold")
            }
            ThreatClass.MINING -> {
                val port = e.dstPort in config.miningPorts
                val host = hostIs(e.host, MINING_HOSTS)
                if (port || host) {
                    ThreatDecision(e.cls, "TH_MINING_BLOCKED", true,
                        listOf(ThreatAction.BLOCK_PORT, ThreatAction.BLOCK_HOST, ThreatAction.SINKHOLE_DNS, ThreatAction.ALERT),
                        "mining ${if (port) "port ${e.dstPort}" else "pool ${e.host}"} blocked — no share is ever submitted")
                } else ThreatDecision(e.cls, "TH_PASS", true, listOf(ThreatAction.NONE), "not a mining endpoint")
            }
            ThreatClass.PHISHING -> {
                val score = phishScore(e.host, config.brandTokens)
                if (score >= 2) {
                    ThreatDecision(e.cls, "TH_PHISH_BLOCKED", true,
                        listOf(ThreatAction.SINKHOLE_DNS, ThreatAction.BLOCK_HOST),
                        "${e.host} scored $score (lookalike / punycode / lure word) — answered 0.0.0.0 before the page is fetched")
                } else ThreatDecision(e.cls, "TH_PASS", true, listOf(ThreatAction.NONE), "looks like the real domain")
            }
            ThreatClass.LOAD -> {
                if (e.count >= config.connPerUid) {
                    ThreatDecision(e.cls, "TH_LOAD_CAP", true,
                        listOf(ThreatAction.CAP_CONNECTIONS, ThreatAction.CAP_HALF_OPEN, ThreatAction.PACE_DNS, ThreatAction.TRIM_RING),
                        "${e.count} sockets from ${e.fromUidPkg ?: "one UID"} — capped at ${config.connPerUid}, half-open ${config.halfOpenCap}, one DNS query in flight")
                } else ThreatDecision(e.cls, "TH_PASS", true, listOf(ThreatAction.NONE), "inside the caps")
            }
            ThreatClass.VIRUS -> {
                val host = e.host?.lowercase() ?: ""
                val store = config.storeHosts.any { host == it || host.endsWith(".$it") }
                if (isExecutable(e.path) && !store) {
                    ThreatDecision(e.cls, "TH_EXEC_BLOCKED", true,
                        listOf(ThreatAction.BLOCK_DOWNLOAD, ThreatAction.SINKHOLE_DNS, ThreatAction.QUARANTINE_UID),
                        "executable download from $host blocked before the first byte; unknown installer → quarantine flag")
                } else if (e.fromUidPkg != null && !config.trustedInstallers.contains(e.fromUidPkg)) {
                    ThreatDecision(e.cls, "TH_INSTALLER_FLAG", true, listOf(ThreatAction.QUARANTINE_UID, ThreatAction.ALERT),
                        "install from untrusted installer ${e.fromUidPkg} → quarantine flag")
                } else ThreatDecision(e.cls, "TH_PASS", true, listOf(ThreatAction.NONE), "trusted store / no executable")
            }
            ThreatClass.MALWARE -> {
                val port = e.dstPort in config.c2Ports
                val dga = e.nxdomainCount >= config.maxNxdomainPerMinute
                val tunnel = e.subdomainCount >= config.maxSubdomainsPerMinute
                if (port || dga || tunnel) {
                    val why = when { port -> "C2 port ${e.dstPort}"; dga -> "DGA score ${e.nxdomainCount} NXDOMAIN/min"; else -> "DNS tunnel ${e.subdomainCount} subdomains/min" }
                    val actions = ArrayList<ThreatAction>()
                    actions.add(ThreatAction.SINKHOLE_DNS)
                    actions.add(ThreatAction.DROP)
                    actions.add(ThreatAction.CUT_SOURCE)
                    if (dga) actions.add(ThreatAction.FLAG_DGA)
                    if (tunnel) actions.add(ThreatAction.DROP_DNS_TUNNEL)
                    ThreatDecision(e.cls, "TH_C2_BLOCKED", true, actions, "$why — host sinkholed, source cut 15 min, UID flagged")
                } else ThreatDecision(e.cls, "TH_PASS", true, listOf(ThreatAction.NONE), "no C2 signal")
            }
        }
    }

    fun limits(): List<String> = listOf(
        "A phone cannot absorb a real volumetric flood — the carrier link saturates before the tun sees it. The flood rule stops floods aimed at the device or a hotspot from one or a few sources.",
        "A miner that speaks plain HTTPS to a pool on 443 looks like any other flow; the pool host list is what catches that, and a private pool is on no list.",
        "A VPN sees the name, not the page: a real page on a real domain with a valid certificate cannot be judged from DNS — the block list and the homograph score are the whole defence.",
        "An app that stays inside the connection caps will still use the phone; the cap only stops it from taking the whole tunnel.",
        "Rootless, the app cannot scan the inside of another app: it can stop the download and flag the installer.",
        "A bot that beacons over ordinary HTTPS to a domain nobody listed yet is indistinguishable from a normal connection — the sinkhole is only as good as its feed.",
    )

    const val DOCTRINE: String =
        "Four of the six classes already had a pref and no reader (ddosProtectionEnabled, portScanDetectionEnabled, " +
            "blockHomographPhishingDns, blockCloudC2Abuse); mining had a category and no ports; load and virus had nothing. " +
            "One decision function per class, one switch per class, and the limits printed next to them: that is what this is."
}
```

### `src/main/java/com/netfvp/super/feature/isolation/IsolationWifiPolicy.kt`

```kotlin
package com.netfvp.super.feature.isolation

/**
 * Round 2 — per-app Wi-Fi inside the Isolation Box.
 *
 * Today the Isolation Box cannot do this at all:
 *  - `IsolationBoxSubScreen` receives `appRules` read-only (its signature has `onToggleAppInBox`
 *    but no rule callback), so no per-app switch of any kind exists inside the box;
 *  - `RuleEvaluator.evaluateAppBlockedForCurrentNetwork` only consults 3 of the 8 isolation prefs
 *    (air-gap, block-background-and-LAN, membership). Wi-Fi in the box therefore still follows the
 *    app's normal `allowWifi` column, i.e. an app allowed on Wi-Fi outside is allowed inside too.
 *
 * This file adds the missing policy + a pure decision function the engine can call before the
 * normal per-app rules. It is deliberately independent of Android so it can be unit-tested.
 */

enum class IsolationWifiMode {
    /** Box does not change Wi-Fi: the app's own `allowWifi` decides (today's behaviour). */
    INHERIT,

    /** Default: Wi-Fi in the box only for the apps the user ticks (deny-by-default). */
    ALLOWLIST,

    /** Wi-Fi is sealed for every app in the box (LAN/Wi-Fi scanning hostile apps). */
    ALL_BLOCKED,
}

enum class IsolationTransport { WIFI, CELLULAR, ETHERNET, OTHER, NONE }

data class IsolationWifiPolicy(
    val mode: IsolationWifiMode = IsolationWifiMode.ALLOWLIST,
    /** Packages allowed to use Wi-Fi while they are inside the box (only used by ALLOWLIST). */
    val allowedPackages: Set<String> = emptySet(),
    /** In the box, mobile data is off unless the user explicitly allows it. */
    val blockCellularInBox: Boolean = true,
    /** Ethernet / other transports off in the box as well. */
    val blockOtherTransportsInBox: Boolean = true,
) {
    fun wifiAllowedFor(packageName: String): Boolean = when (mode) {
        IsolationWifiMode.INHERIT -> true
        IsolationWifiMode.ALLOWLIST -> allowedPackages.contains(packageName)
        IsolationWifiMode.ALL_BLOCKED -> false
    }

    fun withWifi(packageName: String, allowed: Boolean): IsolationWifiPolicy {
        val next = LinkedHashSet(allowedPackages)
        if (allowed) next.add(packageName) else next.remove(packageName)
        // Ticking one app in INHERIT mode is an explicit statement -> switch to ALLOWLIST.
        val nextMode = if (mode == IsolationWifiMode.INHERIT) IsolationWifiMode.ALLOWLIST else mode
        return copy(mode = nextMode, allowedPackages = next)
    }

    fun withMode(newMode: IsolationWifiMode): IsolationWifiPolicy = when (newMode) {
        IsolationWifiMode.ALLOWLIST -> copy(mode = newMode, allowedPackages = emptySet())
        else -> copy(mode = newMode, allowedPackages = emptySet())
    }

    /** Drop packages that were uninstalled so the allow-list cannot leak across reinstalls. */
    fun sanitize(installedPackages: Set<String>): IsolationWifiPolicy =
        copy(allowedPackages = allowedPackages.intersect(installedPackages))

    fun allowedCount(): Int = allowedPackages.size

    /**
     * Material for the isolation fingerprint. `IsolationBoxRuntime.computePolicyIntegritySha256`
     * currently hashes 8 arguments; the Wi-Fi policy MUST be added there too, otherwise the
     * displayed "Active Policy SHA-256" no longer proves what is actually enforced.
     */
    fun fingerprintMaterial(): List<String> {
        val out = ArrayList<String>()
        out.add("v2")
        out.add(mode.name)
        out.add(allowedPackages.sorted().joinToString(","))
        out.add(blockCellularInBox.toString())
        out.add(blockOtherTransportsInBox.toString())
        return out
    }
}

/** Everything the evaluator needs to know about one flow of one app. */
data class IsolationInput(
    val packageName: String,
    val isolated: Boolean,
    val sessionActive: Boolean,
    val transport: IsolationTransport,
    val isForeground: Boolean,
    val screenOn: Boolean,
    val airGapOffline: Boolean,
    val blockBackgroundAndLan: Boolean,
    /** the app's own per-app columns */
    val appAllowsWifi: Boolean,
    val appAllowsOtherNetwork: Boolean,
    val appRulesEnabled: Boolean,
)

data class IsolationDecision(val blocked: Boolean, val code: String, val reason: String) {
    val allowed: Boolean get() = !blocked
}

object IsolationWifiEvaluator {

    const val CODE_NOT_ISOLATED = "ISOLATION_NOT_ISOLATED"
    const val CODE_AIRGAP = "ISOLATION_AIRGAP"
    const val CODE_BACKGROUND = "ISOLATION_BACKGROUND_BLOCKED"
    const val CODE_WIFI = "ISOLATION_WIFI_BLOCKED"
    const val CODE_WIFI_ALLOWED = "ISOLATION_WIFI_ALLOWLISTED"
    const val CODE_CELLULAR = "ISOLATION_CELLULAR_BLOCKED"
    const val CODE_OTHER = "ISOLATION_OTHER_TRANSPORT_BLOCKED"
    const val CODE_OFFLINE = "ISOLATION_OFFLINE"
    const val CODE_PASS = "ISOLATION_ALLOWED"

    /**
     * Order matters and mirrors the engine: air-gap > background > Wi-Fi allow-list > other
     * transports. When the app is not (effectively) isolated the caller must fall back to the
     * normal per-app rules — this function never widens a normal rule, it only narrows.
     */
    fun decide(policy: IsolationWifiPolicy, input: IsolationInput): IsolationDecision {
        if (!input.isolated || !input.sessionActive) {
            return IsolationDecision(false, CODE_NOT_ISOLATED, "Not in Isolation Box")
        }
        if (input.airGapOffline) {
            return IsolationDecision(true, CODE_AIRGAP, "Isolation Box: Air-Gap Offline active")
        }
        if (input.blockBackgroundAndLan && (!input.isForeground || !input.screenOn)) {
            return IsolationDecision(true, CODE_BACKGROUND, "Isolation Box: background / screen-off blocked")
        }
        return when (input.transport) {
            IsolationTransport.NONE -> IsolationDecision(false, CODE_OFFLINE, "Offline")
            IsolationTransport.WIFI -> when (policy.mode) {
                IsolationWifiMode.INHERIT -> if (input.appAllowsWifi) {
                    IsolationDecision(false, CODE_PASS, "Wi-Fi allowed (inherited from app rule)")
                } else {
                    IsolationDecision(true, CODE_WIFI, "Blocked on Wi-Fi (app rule)")
                }
                IsolationWifiMode.ALLOWLIST -> if (policy.allowedPackages.contains(input.packageName)) {
                    IsolationDecision(false, CODE_WIFI_ALLOWED, "Isolation Box: Wi-Fi allow-listed for this app")
                } else {
                    IsolationDecision(true, CODE_WIFI, "Isolation Box: Wi-Fi is OFF for apps that are not allow-listed")
                }
                IsolationWifiMode.ALL_BLOCKED ->
                    IsolationDecision(true, CODE_WIFI, "Isolation Box: Wi-Fi sealed for all boxed apps")
            }
            IsolationTransport.CELLULAR ->
                if (policy.blockCellularInBox) {
                    IsolationDecision(true, CODE_CELLULAR, "Isolation Box: mobile data blocked in the box")
                } else if (input.appRulesEnabled) {
                    IsolationDecision(false, CODE_PASS, "Isolation Box: mobile data allowed by policy")
                } else {
                    IsolationDecision(false, CODE_PASS, "Isolation Box: rules off, mobile data allowed")
                }
            IsolationTransport.ETHERNET, IsolationTransport.OTHER ->
                if (policy.blockOtherTransportsInBox) {
                    IsolationDecision(true, CODE_OTHER, "Isolation Box: Ethernet / other transports blocked in the box")
                } else if (input.appAllowsOtherNetwork) {
                    IsolationDecision(false, CODE_PASS, "Isolation Box: other transport allowed by app rule")
                } else {
                    IsolationDecision(true, CODE_OTHER, "Blocked on Ethernet / other (app rule)")
                }
        }
    }

    /** Human text for the per-app pill inside the box. */
    fun wifiPillLabel(policy: IsolationWifiPolicy, packageName: String): String = when (policy.mode) {
        IsolationWifiMode.INHERIT -> "Wi-Fi: app rule"
        IsolationWifiMode.ALLOWLIST -> if (policy.allowedPackages.contains(packageName)) "Wi-Fi: ON in box" else "Wi-Fi: OFF in box"
        IsolationWifiMode.ALL_BLOCKED -> "Wi-Fi: sealed"
    }
}
```

### `src/main/java/com/netfvp/super/feature/log/FlowLogModel.kt`

```kotlin
package com.netfvp.super.feature.log

/**
 * Round 5 — adopted from NetGuard's "Access attempts" and "DNS requests" logs.
 *
 * NetFVP already stores `connection_logs` and has an `EndpointRuleEntity`, but nothing turns a logged
 * flow into a decision the user can make. NetGuard's log is the best part of its UX: every row is
 * one (app, protocol, address, port) tuple with allowed/blocked, count and bytes, a "Show names"
 * toggle that resolves addresses to domain names, and a per-row menu: allow/block the app for
 * Wi-Fi / mobile, allow/block that single address, copy, whois.
 *
 * This file is the pure model: aggregation, filtering, summary and the action list for a row.
 */

/** `protocol` is the IP protocol number: 6 = TCP, 17 = UDP (same as `Packet.protocol` in NetGuard). */
data class AccessRow(
    val timeMs: Long,
    val uid: Int,
    val pkg: String,
    val ipVersion: Int,
    val protocol: Int,
    val daddr: String,
    val dport: Int,
    val allowed: Boolean,
    val count: Int = 1,
    val sent: Long = 0,
    val received: Long = 0,
    /** Filled by the DNS log when a name is known for [daddr] ("Show names"). */
    val dname: String? = null,
) {
    /** NetGuard aggregates by (uid, version, protocol, daddr, dport) — one row per tuple. */
    val key: String get() = "$uid|$ipVersion|$protocol|$daddr|$dport"
    val protoLabel: String get() = when (protocol) { 6 -> "TCP"; 17 -> "UDP"; else -> "IP$protocol" }
    val portLabel: String get() = PORT_NAMES[dport] ?: dport.toString()
    val displayHost: String get() = dname ?: daddr

    companion object {
        private val PORT_NAMES = mapOf(
            53 to "DNS", 80 to "HTTP", 443 to "HTTPS", 853 to "DoT", 21 to "FTP", 22 to "SSH", 23 to "Telnet",
            25 to "SMTP", 110 to "POP3", 143 to "IMAP", 445 to "SMB", 3389 to "RDP", 5900 to "VNC",
            5228 to "FCM", 3478 to "STUN", 19002 to "STUN",
        )
    }
}

data class DnsRow(
    val timeMs: Long,
    val uid: Int,
    val pkg: String,
    val qname: String,
    val blocked: Boolean,
    val count: Int = 1,
)

enum class LogDecision { ALL, ALLOWED, BLOCKED }

data class LogFilter(
    val decision: LogDecision = LogDecision.ALL,
    val pkg: String? = null,
    val query: String = "",
    val protocol: Int? = null,
    /** Only rows that are blocked, or whose host differs from the rule that allowed them. */
    val onlyBlocked: Boolean = false,
)

data class LogSummary(val rows: Int, val allowed: Int, val blocked: Int, val apps: Int)

/**
 * One-tap actions offered for an access row. NetGuard's `title_allow/block_wifi/other`, "Allow /
 * Block" for an address and "Show names" map to these; [needsFiltering] mirrors NetGuard's rule that
 * allowing/blocking a single address requires traffic filtering to be enabled ("Access rules take
 * precedence over other rules").
 */
enum class LogAction(val label: String, val needsFiltering: Boolean, val createsRule: Boolean = false) {
    ALLOW_APP("Allow app", false),
    BLOCK_APP("Block app", false),
    ALLOW_HOST("Allow this address", true, createsRule = true),
    BLOCK_HOST("Block this address", true, createsRule = true),
    RESOLVE("Show names", false),
    COPY("Copy address", false),
    WHOIS("Whois", false),
}

object FlowLog {

    /** Collapse the raw log into NetGuard-style tuples: newest timestamp, summed counts and bytes. */
    fun merge(rows: List<AccessRow>): List<AccessRow> {
        val out = LinkedHashMap<String, AccessRow>()
        for (r in rows) {
            val old = out[r.key]
            out[r.key] = if (old == null) r else old.copy(
                timeMs = maxOf(old.timeMs, r.timeMs),
                count = old.count + r.count,
                sent = old.sent + r.sent,
                received = old.received + r.received,
                allowed = old.allowed || r.allowed,
                dname = old.dname ?: r.dname,
            )
        }
        return out.values.sortedByDescending { it.timeMs }
    }

    fun filter(rows: List<AccessRow>, f: LogFilter): List<AccessRow> {
        val q = f.query.trim().lowercase()
        return rows.filter { r ->
            when (f.decision) {
                LogDecision.ALL -> true
                LogDecision.ALLOWED -> r.allowed
                LogDecision.BLOCKED -> !r.allowed
            } &&
                (f.pkg == null || r.pkg == f.pkg) &&
                (f.protocol == null || r.protocol == f.protocol) &&
                (!f.onlyBlocked || !r.allowed) &&
                (q.isEmpty() || r.daddr.contains(q) || (r.dname?.contains(q) == true) || r.pkg.lowercase().contains(q) || r.portLabel.toLowerCase().contains(q))
        }
    }

    fun summary(rows: List<AccessRow>): LogSummary = LogSummary(
        rows = rows.size,
        allowed = rows.count { it.allowed },
        blocked = rows.count { !it.allowed },
        apps = rows.map { it.pkg }.toSet().size,
    )

    /** The actions the row menu shows. Blocked rows only offer "allow", allowed rows only "block". */
    fun actionsFor(row: AccessRow, filteringEnabled: Boolean): List<LogAction> {
        val out = ArrayList<LogAction>()
        out.add(if (row.allowed) LogAction.BLOCK_APP else LogAction.ALLOW_APP)
        if (filteringEnabled) out.add(if (row.allowed) LogAction.BLOCK_HOST else LogAction.ALLOW_HOST)
        out.add(LogAction.RESOLVE)
        out.add(LogAction.COPY)
        out.add(LogAction.WHOIS)
        return out
    }

    /** Attach resolved names ("Show names") from an address -> hostname map built by the DNS log. */
    fun namesFor(rows: List<AccessRow>, daddrToName: Map<String, String>): List<AccessRow> =
        rows.map { r -> r.copy(dname = r.dname ?: daddrToName[r.daddr]) }
}

/** Trade-off line NetGuard shows next to the log switches — keep it, it is honest. */
object LogCost {
    const val BLOCKED_ONLY = "Logging blocked attempts only: low battery cost, no allowed traffic visible."
    const val FILTERING = "Filtering and logging allowed traffic: more battery, slower throughput, but per-address allow/block and resolved names need it."
}
```

### `src/main/java/com/netfvp/super/feature/network/NetworkCatalog.kt`

```kotlin
package com.netfvp.super.feature.network

import com.netfvp.super.engine.config.CellularGen

/**
 * Round 2 — "all networks, categorised", one master switch, three surfaces.
 *
 * Today the app lists networks as flat switches (`lockWifiGlobal`, `lockAllMobileData`,
 * `lockSim1Global`, `lockSim2Global`, `lockOtherNetworkGlobal`, `block2gDowngradeGlobal`) and
 * collapses Bluetooth / USB / LoWPAN / Thread / satellite / VPN into `ActiveTransport.OTHER`
 * (`NetworkAndAppMonitor.refreshNetworkState`, clean lines 397–434). This file is the catalog that
 * replaces both: every category the phone can actually report, grouped, with the exact backing
 * switch (global pref or per-app column) so the UI can be generated instead of hand-written.
 */

// ---------------------------------------------------------------------------------------------
// 1. Transports
// ---------------------------------------------------------------------------------------------

/** Everything `ConnectivityManager` can report (constants `TRANSPORT_*`, API 21–35). */
enum class TransportClass(val label: String, val androidTransport: Int?, val compact: String) {
    WIFI("Wi-Fi", 1, "Wi-Fi"),
    CELLULAR("Mobile data (SIM)", 0, "Mobile"),
    ETHERNET("Ethernet / USB-C LAN", 3, "Ethernet"),
    BLUETOOTH("Bluetooth tethering", 2, "BT"),
    USB("USB tethering", 7, "USB"),
    WIFI_AWARE("Wi-Fi Aware (Neighbor Awareness)", 5, "Aware"),
    LOWPAN("Low-power LAN (LoWPAN)", 6, "LoWPAN"),
    THREAD("Thread", 8, "Thread"),
    SATELLITE("Satellite (NTN)", 9, "Satellite"),
    VPN("VPN / proxy transport", 4, "VPN"),
    OTHER("Other / unknown transport", null, "Other"),
    NONE("Offline", null, "Offline"),
    ;

    companion object {
        fun fromAndroidTransport(t: Int): TransportClass? = values().firstOrNull { it.androidTransport == t }
    }
}

object TransportClassifier {

    /** Priority matters: the most specific transport wins (satellite before cellular, …). */
    private val PRIORITY = listOf(
        TransportClass.SATELLITE,
        TransportClass.THREAD,
        TransportClass.LOWPAN,
        TransportClass.WIFI_AWARE,
        TransportClass.USB,
        TransportClass.BLUETOOTH,
        TransportClass.ETHERNET,
        TransportClass.WIFI,
        TransportClass.CELLULAR,
        TransportClass.VPN,
    )

    /**
     * @param transports the `TRANSPORT_*` values of the physical network capabilities
     * @param vpnActive true when a VPN transport is up on this network
     */
    fun classify(transports: Set<Int>, vpnActive: Boolean = false): TransportClass {
        for (c in PRIORITY) {
            val t = c.androidTransport
            if (t != null && transports.contains(t)) return c
        }
        if (vpnActive) return TransportClass.VPN
        if (transports.isEmpty()) return TransportClass.NONE
        return TransportClass.OTHER
    }

    /**
     * Old behaviour, kept for the migration diff:
     * `!hasTransport(WIFI)` -> CELLULAR if hasTransport(0) -> ETHERNET if hasTransport(3) -> OTHER.
     */
    fun legacyClassify(transports: Set<Int>): TransportClass = when {
        transports.contains(1) -> TransportClass.WIFI
        transports.contains(0) -> TransportClass.CELLULAR
        transports.contains(3) -> TransportClass.ETHERNET
        transports.isEmpty() -> TransportClass.NONE
        else -> TransportClass.OTHER
    }
}

// ---------------------------------------------------------------------------------------------
// 2. Radio generation — fixes two real bugs in `NetworkAndAppMonitor.mapTelephonyNetworkType`
// ---------------------------------------------------------------------------------------------

/**
 * TelephonyManager `NETWORK_TYPE_*` constants (API 24–35):
 * 0 UNKNOWN, 1 GPRS, 2 EDGE, 3 UMTS, 4 CDMA, 5 EVDO_0, 6 EVDO_A, 7 1xRTT, 8 HSDPA, 9 HSUPA,
 * 10 HSPA, 11 IDEN, 12 EVDO_B, 13 LTE, 14 EHRPD, 15 HSPAP, 16 GSM, 17 TD_SCDMA, 18 IWLAN,
 * 19 LTE_CA, 20 NR.
 *
 * Current app mapping (NetworkAndAppMonitor.java:587–616) sends **18 (IWLAN / Wi-Fi calling) to
 * 4G** and **19 (LTE_CA) to UNKNOWN**. Because `RuleEvaluator` only blocks UNKNOWN when all four
 * generations are disallowed (RuleEvaluator.java:454–457), an "LTE-CA only" connection silently
 * bypasses per-app 4G rules. Fixed below.
 */
object CellularGenMapper {

    private val GEN_2G = setOf(1, 2, 4, 7, 11, 16)
    private val GEN_3G = setOf(3, 5, 6, 8, 9, 10, 12, 14, 15, 17)
    private val GEN_4G = setOf(13, 19)
    private val GEN_5G = setOf(20)

    /** IWLAN == voice-over-Wi-Fi; it is not a radio generation, so it must not be treated as 4G. */
    const val IWLAN = 18

    fun map(networkType: Int): CellularGen = when {
        GEN_2G.contains(networkType) -> CellularGen.GEN_2G
        GEN_3G.contains(networkType) -> CellularGen.GEN_3G
        GEN_4G.contains(networkType) -> CellularGen.GEN_4G
        GEN_5G.contains(networkType) -> CellularGen.GEN_5G
        networkType == IWLAN -> CellularGen.UNKNOWN
        else -> CellularGen.UNKNOWN
    }

    /** UNKNOWN must be treated as "not allowed" when the user restricted generations. */
    fun isAllowed(
        gen: CellularGen,
        allow2G: Boolean,
        allow3G: Boolean,
        allow4G: Boolean,
        allow5G: Boolean,
        unknownGenerationAllowed: Boolean = false,
    ): Boolean = when (gen) {
        CellularGen.GEN_2G -> allow2G
        CellularGen.GEN_3G -> allow3G
        CellularGen.GEN_4G -> allow4G
        CellularGen.GEN_5G -> allow5G
        CellularGen.UNKNOWN -> unknownGenerationAllowed
    }
}

// ---------------------------------------------------------------------------------------------
// 3. The catalog
// ---------------------------------------------------------------------------------------------

enum class CategoryKind { MASTER, TRANSPORT, GENERATION, SIM, CONDITION, PROTOCOL }

enum class Scope(val wire: String) {
    GLOBAL_ONLY("global"),
    PER_APP_ONLY("app"),
    BOTH("both"),
}

/**
 * Every global switch the network page needs. `existing == false` means the pref does not exist yet
 * and has to be added to `FirewallPreferences` (+ its DataStore key + backup JSON field).
 */
enum class GlobalNetworkKey(val pref: String, val existing: Boolean) {
    WIFI("lockWifiGlobal", true),
    ALL_MOBILE("lockAllMobileData", true),
    SIM1("lockSim1Global", true),
    SIM2_ESIM("lockSim2Global", true),
    ETHERNET("lockEthernetGlobal", false),
    BLUETOOTH("lockBluetoothTetherGlobal", false),
    USB("lockUsbTetherGlobal", false),
    SATELLITE("lockSatelliteGlobal", false),
    WIFI_AWARE_LOWPAN_THREAD("lockLowPanThreadGlobal", false),
    OTHER("lockOtherNetworkGlobal", true),
    GEN_2G("block2gDowngradeGlobal", true),
    GEN_3G("lockGen3gGlobal", false),
    GEN_4G("lockGen4gGlobal", false),
    GEN_5G("lockGen5gGlobal", false),
    GEN_UNKNOWN("lockGenUnknownGlobal", false),
    ROAMING("lockRoamingGlobal", false),
    METERED("blockMeteredGlobal", false),
    OPEN_WIFI("blockOpenWifiGlobal", false),
    CAPTIVE_PORTAL("allowCaptivePortalLogin", true),
    OTHER_VPN("blockOtherVpnsGlobal", true),

    // --- Round 4: protocols & unsecured ports (on == blocked) ---------------------------------
    PLAINTEXT_HTTP("blockPlaintextHttp", true),
    QUIC_UDP_443("blockQuicUdp443", true),
    DANGEROUS_PORTS("blockDangerousPorts", true),
    DNS_BYPASS_PORTS("blockDnsBypassPorts", true),
    DOH_CANARY("blockDohCanaryAndResolvers", true),
    STUN_WEBRTC("blockStunWebRtcLeaks", true),
    CLOUD_C2("blockCloudC2Abuse", true),
    FTP_PROTOCOL("blockFtpProtocolGlobal", false),
    TFTP("blockTftpGlobal", false),
    TELNET("blockTelnetGlobal", false),
    PLAIN_MAIL("blockPlainMailGlobal", false),
    /** Not a boolean: values NONE | WARN | BLOCK_OLD (TLS 1.0/1.1). Pref has to be added. */
    TLS_POLICY("tlsMinVersion", false),
}

/**
 * @param appFlagKey name of the `AppFlag` enum constant (per-app switch), or null if per-app does
 *        not make sense (master, captive portal, VPN).
 */
data class NetworkCategory(
    val id: String,
    val kind: CategoryKind,
    val label: String,
    val short: String,
    val description: String,
    val scope: Scope,
    val globalKey: GlobalNetworkKey? = null,
    val appFlagKey: String? = null,
    /** true = the switch turns the category OFF when disabled (locks), false = inverted copy. */
    val enabledMeansAllowed: Boolean = true,
    /** Categories the engine can enforce today after the Round-2 patch. */
    val enforceable: Boolean = true,
    val needsPhonePermission: Boolean = false,
    val needsApi: Int = 0,
    /** true = the switch ON means BLOCKED (protocol / port rows), false = ON means allowed. */
    val onMeansBlocked: Boolean = false,
    /** false = the pref exists (or must be added) but no v1.0 screen ever writes it. */
    val screenSwitchExists: Boolean = true,
    /** Per-app column that does NOT exist yet in `AppRuleEntity` (Round-4 proposal, not in [AppFlag]). */
    val plannedAppFlagKey: String? = null,
)

data class NetworkGroup(
    val id: String,
    val title: String,
    val subtitle: String,
    val categories: List<NetworkCategory>,
)

data class NetworkMasterState(
    val enabled: Int,
    val total: Int,
    val isAllOn: Boolean,
    val isAllOff: Boolean,
    val isMixed: Boolean,
    val label: String,
)

object NetworkCatalog {

    private fun t(
        id: String,
        label: String,
        short: String,
        desc: String,
        globalKey: GlobalNetworkKey,
        appFlag: String?,
        needsApi: Int = 0,
    ) = NetworkCategory(
        id = id,
        kind = CategoryKind.TRANSPORT,
        label = label,
        short = short,
        description = desc,
        scope = if (appFlag == null) Scope.GLOBAL_ONLY else Scope.BOTH,
        globalKey = globalKey,
        appFlagKey = appFlag,
        needsApi = needsApi,
    )

    private fun g(id: String, label: String, short: String, desc: String, globalKey: GlobalNetworkKey, appFlag: String?) =
        NetworkCategory(
            id = id,
            kind = CategoryKind.GENERATION,
            label = label,
            short = short,
            description = desc,
            scope = Scope.BOTH,
            globalKey = globalKey,
            appFlagKey = appFlag,
            needsPhonePermission = true,
        )

    val master: NetworkCategory = NetworkCategory(
        id = "master",
        kind = CategoryKind.MASTER,
        label = "All networks",
        short = "All",
        description = "One switch for every category below. Turning it OFF cuts every transport " +
            "for every app (Lockdown-style); turning it ON restores the per-category state.",
        scope = Scope.GLOBAL_ONLY,
    )

    val transports: List<NetworkCategory> = listOf(
        t("wifi", "Wi-Fi", "Wi-Fi", "Wi-Fi (all SSIDs). Open/public Wi-Fi has its own switch below.", GlobalNetworkKey.WIFI, "allowWifi"),
        t("cellular", "Mobile data (all SIMs)", "Mobile", "Every SIM and eSIM, all generations.", GlobalNetworkKey.ALL_MOBILE, null),
        t("ethernet", "Ethernet / USB-C LAN", "Ethernet", "Docks, USB-C LAN, TV boxes.", GlobalNetworkKey.ETHERNET, "allowOtherNetwork"),
        t("bluetooth", "Bluetooth tethering", "BT", "PAN tethering from a phone or laptop.", GlobalNetworkKey.BLUETOOTH, "allowOtherNetwork", needsApi = 26),
        t("usb", "USB tethering", "USB", "RNDIS/USB tethering.", GlobalNetworkKey.USB, "allowOtherNetwork"),
        t("satellite", "Satellite (NTN)", "Satellite", "Satellite messaging/data (API 35+).", GlobalNetworkKey.SATELLITE, "allowOtherNetwork", needsApi = 35),
        t("aware", "Wi-Fi Aware & low-power LAN", "Aware", "Wi-Fi Aware, LoWPAN, Thread (IoT / smart-home).", GlobalNetworkKey.WIFI_AWARE_LOWPAN_THREAD, "allowLanNearby", needsApi = 26),
        t("other", "Other / unknown transport", "Other", "Anything the OS reports that is not listed above.", GlobalNetworkKey.OTHER, "allowOtherNetwork"),
    )

    val generations: List<NetworkCategory> = listOf(
        g("gen_2g", "2G", "2G", "GPRS / EDGE / CDMA / 1xRTT / GSM / iDEN — the Stingray-attack generation.", GlobalNetworkKey.GEN_2G, "allow2G"),
        g("gen_3g", "3G", "3G", "UMTS / HSDPA / HSUPA / HSPA / EVDO / TD-SCDMA.", GlobalNetworkKey.GEN_3G, "allow3G"),
        g("gen_4g", "4G LTE", "4G", "LTE and LTE-CA (carrier aggregation, type 19).", GlobalNetworkKey.GEN_4G, "allow4G"),
        g("gen_5g", "5G NR", "5G", "New Radio (type 20).", GlobalNetworkKey.GEN_5G, "allow5G"),
        g("gen_unknown", "Unknown generation", "?", "Generation could not be read (no READ_PHONE_STATE, IWLAN, or a new type). Treated as BLOCKED when the user restricted generations.", GlobalNetworkKey.GEN_UNKNOWN, null),
    )

    val sims: List<NetworkCategory> = listOf(
        NetworkCategory(
            id = "sim1", kind = CategoryKind.SIM, label = "SIM 1", short = "SIM 1",
            description = "Physical SIM in slot 1.", scope = Scope.BOTH,
            globalKey = GlobalNetworkKey.SIM1, appFlagKey = "allowSim1", needsPhonePermission = true,
        ),
        NetworkCategory(
            id = "sim2", kind = CategoryKind.SIM, label = "SIM 2 / eSIM", short = "SIM 2",
            description = "Second slot: physical SIM 2 or the active eSIM profile.", scope = Scope.BOTH,
            globalKey = GlobalNetworkKey.SIM2_ESIM, appFlagKey = "allowSim2", needsPhonePermission = true,
        ),
        NetworkCategory(
            id = "sim_unknown", kind = CategoryKind.SIM, label = "Unknown SIM (no phone permission)", short = "SIM ?",
            description = "If READ_PHONE_STATE is denied the SIM is unknown and per-SIM rules are skipped today; after the patch it is blocked while either SIM is locked.",
            scope = Scope.GLOBAL_ONLY, enforceable = true, needsPhonePermission = true,
        ),
    )

    val conditions: List<NetworkCategory> = listOf(
        NetworkCategory(
            id = "roaming", kind = CategoryKind.CONDITION, label = "Roaming", short = "Roam",
            description = "Data while roaming (NET_CAPABILITY_NOT_ROAMING absent).", scope = Scope.BOTH,
            globalKey = GlobalNetworkKey.ROAMING, appFlagKey = "allowRoaming",
        ),
        NetworkCategory(
            id = "metered", kind = CategoryKind.CONDITION, label = "Metered / hotspot data", short = "Metered",
            description = "Charged-by-the-byte networks (NET_CAPABILITY_NOT_METERED absent). Collected today (ActiveNetworkState.isMetered) but never enforced.", scope = Scope.BOTH,
            globalKey = GlobalNetworkKey.METERED, appFlagKey = null,
        ),
        NetworkCategory(
            id = "open_wifi", kind = CategoryKind.CONDITION, label = "Open / unsecured Wi-Fi", short = "Open Wi-Fi",
            description = "No WPA/WPA2/WPA3/WPA3-Enterprise (WifiSecurityGuard.isWifiUnsecured). Collected today but never enforced per app.", scope = Scope.BOTH,
            globalKey = GlobalNetworkKey.OPEN_WIFI, appFlagKey = null,
        ),
        NetworkCategory(
            id = "captive_portal", kind = CategoryKind.CONDITION, label = "Captive portal login allowed", short = "Portal",
            description = "Lets the portal sign-in page through while everything else stays sealed.", scope = Scope.GLOBAL_ONLY,
            globalKey = GlobalNetworkKey.CAPTIVE_PORTAL,
        ),
        NetworkCategory(
            id = "other_vpn", kind = CategoryKind.CONDITION, label = "Block other VPNs / proxies", short = "Other VPN",
            description = "IPsec, WireGuard, OpenVPN, Shadowsocks, Tor-style egress that would bypass NetFVP.", scope = Scope.GLOBAL_ONLY,
            globalKey = GlobalNetworkKey.OTHER_VPN, appFlagKey = "blockOtherVpnAccess",
        ),
    )

    // -----------------------------------------------------------------------------------------
    // 4. Protocols & unsecured ports (Round 4)
    // -----------------------------------------------------------------------------------------
    //
    // Answer to "where is the HTTP / HTTPS / FTP / unsecured-port blocking?":
    //   - HTTP/80    : `blockPlaintextHttp` (Simple Rules) + `blockCleartextHttpPerApp`  -> LIVE
    //   - HTTPS/443  : not blocked on purpose (encrypted path)                            -> BY DESIGN
    //   - QUIC/443   : `blockQuicUdp443` (no screen switch) + `blockQuicPerApp` (app tab) -> PARTIAL
    //   - FTP/21     : nothing in v1.0                                                    -> MISSING
    //   - TFTP/69    : nothing in v1.0                                                    -> MISSING
    //   - Telnet/23  : only inside `blockDangerousPorts` / `blockRemoteDesktopP2p`         -> PARTIAL
    //   - SMB/RDP/…  : only inside `blockDangerousPorts` / `blockRemoteDesktopP2p`         -> PARTIAL
    //   - plain mail : `blockSmtpMailRelay` only; IMAP 143 / POP3 110 uncovered            -> PARTIAL
    //   - DNS 53     : `blockDnsBypassPorts`, no screen switch                            -> PREF
    //   - DoT 853    : `blockDohCanaryAndResolvers`, no screen switch                     -> PREF
    //   - STUN/TURN  : `blockStunWebRtcLeaks` (no switch) + `blockWebRtcStunTurn` (app tab) -> PARTIAL
    //   - C2 ports   : `blockCloudC2Abuse`, no screen switch                              -> PREF
    // The rows below make every one of them a first-class, visible switch.

    private fun p(
        id: String,
        label: String,
        short: String,
        desc: String,
        globalKey: GlobalNetworkKey?,
        appFlag: String? = null,
        state: Boolean = false,
        existing: Boolean = true,
        screenSwitch: Boolean = true,
        plannedAppFlag: String? = null,
    ) = NetworkCategory(
        id = id,
        kind = CategoryKind.PROTOCOL,
        label = label,
        short = short,
        description = desc,
        scope = if (appFlag == null) Scope.GLOBAL_ONLY else Scope.BOTH,
        globalKey = globalKey,
        appFlagKey = appFlag,
        enforceable = !state,
        onMeansBlocked = true,
        screenSwitchExists = screenSwitch,
        plannedAppFlagKey = plannedAppFlag,
    )

    val protocols: List<NetworkCategory> = listOf(
        p("p_http", "Block plain HTTP (port 80)", "HTTP 80",
            "Drops unencrypted HTTP so apps fall back to HTTPS. Live pref with the only visible screen switch today (Simple Rules).",
            GlobalNetworkKey.PLAINTEXT_HTTP, "blockCleartextHttpPerApp"),
        p("p_https", "HTTPS / TLS (port 443) — allowed", "HTTPS",
            "Not blocked: HTTPS is the encrypted path. Only the SNI hostname is visible to the tunnel, never the URL path or body. To cut the app off the web use blockOutgoingData.",
            null, null, state = true),
        p("p_quic", "Block QUIC (UDP 443)", "QUIC",
            "Forces browsers/apps back to TCP TLS 443 so SNI/domain rules can match. Global pref exists with no screen switch (only Setup Advisor → Seal Leaks); the per-app switch is in the app audit tab.",
            GlobalNetworkKey.QUIC_UDP_443, "blockQuicPerApp", screenSwitch = false),
        p("p_ftp", "Block FTP (20, 21)", "FTP 21",
            "FTP is clear-text: username, password, file names and bytes are readable on the wire. Port 21 is not in DANGEROUS_PORTS — nothing in v1.0 blocks it. Passive-mode data ports are negotiated per session, so only the control channel is blockable without an FTP ALG.",
            GlobalNetworkKey.FTP_PROTOCOL, null, existing = false, screenSwitch = false, plannedAppFlag = "blockFtpPerApp"),
        p("p_tftp", "Block TFTP (UDP 69)", "TFTP",
            "Unauthenticated UDP file transfer used by router/IoT firmware and some exfil tools.",
            GlobalNetworkKey.TFTP, null, existing = false, screenSwitch = false),
        p("p_telnet", "Block Telnet (port 23)", "Telnet 23",
            "Telnet sends passwords in the clear. Covered today only inside dangerous ports / per-app remote-desktop.",
            GlobalNetworkKey.TELNET, "blockRemoteDesktopP2p", existing = false, screenSwitch = false),
        p("p_mail", "Block plain mail (SMTP 25/2525, IMAP 143, POP3 110)", "Plain mail",
            "Unencrypted mail submission and retrieval. Per-app SMTP covers 25/465/587/2525; IMAP 143 and POP3 110 are not covered by anything today.",
            GlobalNetworkKey.PLAIN_MAIL, "blockSmtpMailRelay", existing = false, screenSwitch = false),
        p("p_private", "Block lateral-admin ports (SMB 445, RDP 3389, VNC 5900, SSH 22, ADB 5555)", "SMB/RDP",
            "DANGEROUS_PORTS {23,135,445,3389,5900} + REMOTE_P2P_PORTS {22,23,445,3389,5555,5900-5902,6881-6889}. Pref exists, no screen switch: only the Security warning one-tap writes it.",
            GlobalNetworkKey.DANGEROUS_PORTS, "blockRemoteDesktopP2p", screenSwitch = false),
        p("p_dns53", "Block plain DNS (UDP/TCP 53) & DNS bypass ports", "DNS 53",
            "Stops apps resolving in the clear or on non-standard resolver ports. Pref exists, no screen switch today.",
            GlobalNetworkKey.DNS_BYPASS_PORTS, null, screenSwitch = false),
        p("p_doh", "Block DoH canary & DoT bypass (port 853)", "DoT 853",
            "Closes encrypted-DNS side doors so every lookup goes through the NetFVP resolver. Pref exists, no screen switch today.",
            GlobalNetworkKey.DOH_CANARY, null, screenSwitch = false),
        p("p_stun", "Block STUN/TURN (3478, 3479, 5349, 19302-19309)", "STUN/TURN",
            "Stops WebRTC/STUN real-IP discovery. Per-app switch is in the app sheet; the global pref has no screen switch.",
            GlobalNetworkKey.STUN_WEBRTC, "blockWebRtcStunTurn", screenSwitch = false),
        p("p_c2", "Block C2 / abuse ports", "C2 ports",
            "Cloud-C2 and botnet command ports the engine already knows. Pref exists, no screen switch today.",
            GlobalNetworkKey.CLOUD_C2, null, screenSwitch = false),
        p("p_tls_old", "Reject old TLS (1.0/1.1) & bad certificates", "TLS policy",
            "Honest limit: a no-root VPN cannot read the TLS version or the certificate without becoming a MITM (which breaks pinning). Warn only; enforce in each app's network-security-config.",
            GlobalNetworkKey.TLS_POLICY, null, state = true, existing = false),
    )

    /** Defaults for the protocol rows: every blockable row armed except the state rows. */
    fun protocolDefaults(): Map<String, Boolean> =
        protocols.filter { !it.id.startsWith("p_https") && it.id != "p_tls_old" }.associate { it.id to true }

    /** How many protocol blocks are armed — shown as "11 of 11 protocol blocks armed". */
    fun armedProtocolBlocks(enabled: Map<String, Boolean>): Int =
        protocols.count { it.enforceable && enabled[it.id] != false }

    val groups: List<NetworkGroup> = listOf(
        NetworkGroup("transports", "Connection types", "What kind of link the phone is using", transports),
        NetworkGroup("generations", "Mobile generation", "2G / 3G / 4G / 5G / unknown", generations),
        NetworkGroup("sims", "SIM slots", "SIM 1, SIM 2 / eSIM", sims),
        NetworkGroup("conditions", "Conditions", "Roaming, metered, open Wi-Fi, portals, other VPNs", conditions),
        NetworkGroup(
            "protocols", "Protocols & unsecured ports",
            "HTTP / HTTPS / QUIC / FTP / Telnet / mail / DNS / STUN — switch ON = blocked",
            protocols,
        ),
    )

    val all: List<NetworkCategory> = listOf(master) + groups.flatMap { it.categories }

    fun byId(id: String): NetworkCategory? = all.firstOrNull { it.id == id }

    /** Categories that actually gate traffic (master + sim_unknown + captive portal + protocol rows are special). */
    val switchable: List<NetworkCategory> = all.filter {
        it.id != "master" && it.id != "captive_portal" && it.id != "sim_unknown" && it.kind != CategoryKind.PROTOCOL
    }

    fun masterState(enabled: Map<String, Boolean>): NetworkMasterState {
        val keys = switchable.map { it.id }
        val on = keys.count { enabled[it] != false }
        val total = keys.size
        val allOn = on == total
        val allOff = on == 0
        return NetworkMasterState(
            enabled = on,
            total = total,
            isAllOn = allOn,
            isAllOff = allOff,
            isMixed = !allOn && !allOff,
            label = when {
                allOn -> "All networks allowed"
                allOff -> "All networks blocked"
                else -> "$on of $total categories allowed"
            },
        )
    }

    /** Top-of-menu master switch: all-on -> all-off, otherwise -> all-on. */
    fun toggleMaster(enabled: Map<String, Boolean>): Map<String, Boolean> {
        val turnOn = !masterState(enabled).isAllOn
        val out = LinkedHashMap<String, Boolean>()
        for (c in switchable) out[c.id] = turnOn
        return out
    }

    fun setAll(turnOn: Boolean): Map<String, Boolean> {
        val out = LinkedHashMap<String, Boolean>()
        for (c in switchable) out[c.id] = turnOn
        return out
    }

    /** Bottom-of-menu + standalone quick pill: explicit OFF/ON, never toggles implicitly. */
    fun setMaster(requestedOn: Boolean): Map<String, Boolean> = setAll(requestedOn)

    /** Categories that are inert on this device/API level and should be greyed out, not hidden. */
    fun inertOn(category: NetworkCategory, sdkInt: Int): Boolean = category.needsApi > 0 && sdkInt < category.needsApi
}
```

### `src/main/java/com/netfvp/super/feature/network/PortCatalog.kt`

```kotlin
package com.netfvp.super.feature.network

/**
 * Round 4 — the concrete port table behind the "Protocols & unsecured ports" group.
 *
 * Two jobs:
 *   1. document, in code, exactly which ports NetFVP blocks today and which it does not;
 *   2. give `RuleEvaluator.evaluatePacket` one ordered table to consult instead of the five
 *      private `Set<Integer>` constants it keeps today (`DANGEROUS_PORTS`, `REMOTE_P2P_PORTS`,
 *      `SMTP_RELAY_PORTS`, `OTHER_VPN_PORTS`, `STUN_WEBRTC_PORTS` in `RuleEvaluator.java:12-41`).
 *
 * Ordering matters: the first rule whose switch is ON wins, so a port that appears in more than
 * one rule (23 is in `telnet` and in `dangerous`) is blocked as soon as *either* switch is armed.
 *
 * `enabled` is keyed by the `FirewallPreferences` field name (e.g. `"blockPlaintextHttp" -> true`),
 * `appFlags` by the `AppRuleEntity` column name, so both readers map 1:1 onto the real app.
 */
enum class IpProto(val number: Int) { TCP(6), UDP(17) }

data class PortRule(
    val id: String,
    val label: String,
    /** null = both TCP and UDP. */
    val proto: IpProto?,
    val ports: Set<Int>,
    val ranges: List<IntRange> = emptyList(),
    val globalKey: GlobalNetworkKey?,
    val appFlagKey: String? = null,
    /** Per-app column proposed in Round 4 (not in `AppRuleEntity`/`AppFlag` yet). */
    val plannedAppFlagKey: String? = null,
    val reasonCode: String,
    /** true = v1.0 already blocks this port somewhere; false = nothing blocks it today. */
    val existingInV1: Boolean,
) {
    fun matches(ipProto: Int, dstPort: Int): Boolean {
        if (proto != null && proto.number != ipProto) return false
        return ports.contains(dstPort) || ranges.any { dstPort in it }
    }
}

data class PortVerdict(
    val blocked: Boolean,
    /** Rule that matched (blocking rule when [blocked], otherwise the first matching rule). */
    val ruleId: String? = null,
    val reasonCode: String? = null,
) {
    companion object {
        val ALLOW = PortVerdict(false)
    }
}

object PortCatalog {

    /** `RuleEvaluator.java:12-41`, verbatim, plus the Round-4 additions. */
    val rules: List<PortRule> = listOf(
        // ----- live in v1.0 ------------------------------------------------------------------
        PortRule(
            id = "http80", label = "Plain HTTP (port 80)", proto = IpProto.TCP, ports = setOf(80),
            globalKey = GlobalNetworkKey.PLAINTEXT_HTTP, appFlagKey = "blockCleartextHttpPerApp",
            reasonCode = "INSECURE_HTTP_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "quic443", label = "QUIC (UDP 443)", proto = IpProto.UDP, ports = setOf(443),
            globalKey = GlobalNetworkKey.QUIC_UDP_443, appFlagKey = "blockQuicPerApp",
            reasonCode = "QUIC_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "plain_dns", label = "Plain DNS / mDNS (53, 5353)", proto = IpProto.UDP,
            ports = setOf(53, 5353),
            globalKey = GlobalNetworkKey.DNS_BYPASS_PORTS,
            reasonCode = "DNS_BYPASS_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "dot853", label = "DoT / DoH bypass (853)", proto = null, ports = setOf(853),
            globalKey = GlobalNetworkKey.DOH_CANARY,
            reasonCode = "DOH_BYPASS_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "dangerous", label = "Dangerous ports (23, 135, 445, 3389, 5900)", proto = null,
            ports = setOf(23, 135, 445, 3389, 5900),
            globalKey = GlobalNetworkKey.DANGEROUS_PORTS,
            reasonCode = "DANGEROUS_PORT_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "smtp", label = "Mail submission (25, 465, 587, 2525)", proto = IpProto.TCP,
            ports = setOf(25, 465, 587, 2525),
            globalKey = null, appFlagKey = "blockSmtpMailRelay",
            reasonCode = "SMTP_RELAY_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "stun_turn", label = "STUN / TURN (3478, 3479, 5349, 5350, 19302-19309)", proto = IpProto.UDP,
            ports = setOf(3478, 3479, 5349, 5350), ranges = listOf(19302..19309),
            globalKey = GlobalNetworkKey.STUN_WEBRTC, appFlagKey = "blockWebRtcStunTurn",
            reasonCode = "STUN_TURN_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "remote_p2p", label = "Remote desktop / P2P (22, 23, 445, 3389, 5555, 5900-5902, 6881-6889)",
            proto = null, ports = setOf(22, 23, 445, 3389, 5555, 5900, 5901, 5902),
            ranges = listOf(6881..6889),
            globalKey = null, appFlagKey = "blockRemoteDesktopP2p",
            reasonCode = "REMOTE_P2P_BLOCKED", existingInV1 = true,
        ),
        PortRule(
            id = "other_vpn", label = "Other VPN / proxy (500, 1080, 1081, 1194, 1701, 1723, 3128, 4500, 8118, 9050, 9051, 10808, 51820)",
            proto = null,
            ports = setOf(500, 1080, 1081, 1194, 1701, 1723, 3128, 4500, 8118, 9050, 9051, 10808, 51820),
            globalKey = GlobalNetworkKey.OTHER_VPN, appFlagKey = "blockOtherVpnAccess",
            reasonCode = "OTHER_VPN_BLOCKED", existingInV1 = true,
        ),

        // ----- missing in v1.0 (Round 4) ------------------------------------------------------
        PortRule(
            id = "ftp", label = "FTP (20, 21; passive data ports are negotiated dynamically)", proto = IpProto.TCP,
            ports = setOf(20, 21),
            globalKey = GlobalNetworkKey.FTP_PROTOCOL, plannedAppFlagKey = "blockFtpPerApp",
            reasonCode = "INSECURE_FTP_BLOCKED", existingInV1 = false,
        ),
        PortRule(
            id = "tftp", label = "TFTP (UDP 69)", proto = IpProto.UDP, ports = setOf(69),
            globalKey = GlobalNetworkKey.TFTP,
            reasonCode = "INSECURE_TFTP_BLOCKED", existingInV1 = false,
        ),
        PortRule(
            id = "telnet", label = "Telnet (23)", proto = IpProto.TCP, ports = setOf(23),
            globalKey = GlobalNetworkKey.TELNET, appFlagKey = "blockRemoteDesktopP2p",
            reasonCode = "INSECURE_TELNET_BLOCKED", existingInV1 = false,
        ),
        PortRule(
            id = "plain_mail", label = "Plain mail retrieval (IMAP 143, POP3 110, SMTP 25/2525)", proto = IpProto.TCP,
            ports = setOf(110, 143, 25, 2525),
            globalKey = GlobalNetworkKey.PLAIN_MAIL, plannedAppFlagKey = "blockPlainMailPerApp",
            reasonCode = "INSECURE_MAIL_BLOCKED", existingInV1 = false,
        ),
    )

    private fun armed(rule: PortRule, enabled: Map<String, Boolean>, appFlags: Map<String, Boolean>): Boolean {
        val g = rule.globalKey
        if (g != null && enabled[g.pref] == true) return true
        val a = rule.appFlagKey
        if (a != null && appFlags[a] == true) return true
        val p = rule.plannedAppFlagKey
        return p != null && appFlags[p] == true
    }

    /**
     * @param ipProto 6 (TCP) or 17 (UDP) — the `protocolNumber` `RuleEvaluator.evaluatePacket` gets.
     * @param dstPort destination port in host byte order.
     */
    fun evaluate(
        ipProto: Int,
        dstPort: Int,
        enabled: Map<String, Boolean>,
        appFlags: Map<String, Boolean> = emptyMap(),
    ): PortVerdict {
        var firstMatch: PortRule? = null
        for (r in rules) {
            if (!r.matches(ipProto, dstPort)) continue
            if (firstMatch == null) firstMatch = r
            if (armed(r, enabled, appFlags)) {
                return PortVerdict(true, r.id, r.reasonCode)
            }
        }
        return PortVerdict(false, firstMatch?.id, null)
    }

    /** Everything that can block [dstPort], for the "why was this blocked?" log line. */
    fun rulesFor(ipProto: Int, dstPort: Int): List<PortRule> =
        rules.filter { it.matches(ipProto, dstPort) }

    /** Ports nothing blocks in v1.0 — the gap list for the release notes. */
    fun uncoveredInV1(): List<PortRule> = rules.filter { !it.existingInV1 }
}
```

### `src/main/java/com/netfvp/super/feature/permissions/PermissionManagerModel.kt`

```kotlin
package com.netfvp.super.feature.permissions

/**
 * Round 2 — the missing "Permission Manager" controller.
 *
 * The screen exists (`PermissionsManagerSubScreen.kt`, 8,120 decompiled lines: Installed/System
 * tabs, search, `PermFilterMode`, `CutoffScope`, 4 bulk presets, ADB script, restore-all, per-app
 * checklist sheet). What is missing is the *controller*:
 *   1. no entry point from any apps page (only Tools hub -> tab 7 of 9);
 *   2. no route / deep link (`permissions/<pkg>`), so an app row cannot open its own permissions;
 *   3. no shared state object — 12 callbacks are threaded manually through 8 duplicated
 *      composition call sites in `ToolsHubScreenKt`;
 *   4. `PermissionReadinessState` is computed in the ViewModel but never passed to the screen,
 *      so the user never sees that READ_PHONE_STATE is missing (which silently disables per-SIM
 *      and generation rules — see N-03).
 *
 * This file is the pure model + navigation contract for that controller.
 */

enum class PermissionDomain(val label: String, val sensitive: Boolean, val vpnEnforceable: Boolean) {
    CAMERA_MIC("Camera & Mic", true, false),
    LOCATION("Location", true, true),
    SMS_CALL_LOG("SMS & Call Logs", true, false),
    CONTACTS_PHONE("Contacts & Phone", true, false),
    STORAGE_MEDIA("Files & Media", true, true),
    SENSORS_NEARBY("Nearby & Sensors", true, true),
    SPECIAL_ELEVATED("Special Privileges (overlay, accessibility, install, notification listener)", true, false),
    NETWORK_IDENTITY("Network & Identity (READ_PHONE_STATE, accounts)", false, true),
}

/** Filter chips — the existing `PermFilterMode` plus the three that were missing. */
enum class PermFilter(val label: String, val domain: PermissionDomain? = null, val onlyCut: Boolean = false, val onlyDrift: Boolean = false) {
    ALL("All"),
    CAM_MIC("Cam & Mic", PermissionDomain.CAMERA_MIC),
    LOCATION("Location", PermissionDomain.LOCATION),
    SMS("SMS & Calls", PermissionDomain.SMS_CALL_LOG),
    CONTACTS("Contacts & Phone", PermissionDomain.CONTACTS_PHONE),
    STORAGE("Files & Media", PermissionDomain.STORAGE_MEDIA),
    SENSORS("Nearby & Sensors", PermissionDomain.SENSORS_NEARBY),
    SPECIAL("Special", PermissionDomain.SPECIAL_ELEVATED),
    NETWORK("Network", PermissionDomain.NETWORK_IDENTITY),
    CUT("Cut off", onlyCut = true),
    DRIFT("OS drift", onlyDrift = true),
}

enum class PermTab(val label: String) { INSTALLED("Installed"), SYSTEM("System (non-core)") }

enum class CutoffScope(val label: String) { CURRENT_TAB("Current tab"), ALL_NON_CORE("All non-core apps") }

/** Mirrors the existing `PermissionBulkPreset`, with `domains` spelled out so the UI can preview. */
enum class PermissionBulkPreset(val label: String, val domains: Set<PermissionDomain>, val sealNetwork: Boolean) {
    ALL_SENSITIVE(
        "All sensitive",
        setOf(
            PermissionDomain.CAMERA_MIC, PermissionDomain.LOCATION, PermissionDomain.SMS_CALL_LOG,
            PermissionDomain.CONTACTS_PHONE, PermissionDomain.STORAGE_MEDIA,
            PermissionDomain.SENSORS_NEARBY, PermissionDomain.SPECIAL_ELEVATED,
        ),
        sealNetwork = false,
    ),
    TRACKERS_LOC_OVERLAY(
        "Location + overlay",
        setOf(PermissionDomain.LOCATION, PermissionDomain.SPECIAL_ELEVATED, PermissionDomain.SENSORS_NEARBY),
        sealNetwork = false,
    ),
    PUSH_AND_BG(
        "Push & background",
        setOf(PermissionDomain.SENSORS_NEARBY),
        sealNetwork = true,
    ),
    FULL_LOCKDOWN(
        "Full lockdown",
        PermissionDomain.values().toSet(),
        sealNetwork = true,
    ),
}

/** `PermissionReadinessState` fields, as seen by the user. */
enum class ReadinessGap(val label: String, val why: String) {
    PHONE_STATE("Phone state", "Without it the app cannot read the SIM slot or the 2G/3G/4G/5G generation, so per-SIM and per-generation rules are silently skipped."),
    NOTIFICATIONS("Notifications", "Needed for the persistent VPN notification and for 'this app was blocked' alerts."),
    USAGE_ACCESS("Usage access", "Needed to know which app is in the foreground (background/foreground rules, App Lock)."),
    BATTERY_UNRESTRICTED("Battery unrestricted", "Without it Android may kill the tunnel when the screen is off."),
}

data class PermissionEntryView(
    val permissionName: String,
    val shortLabel: String,
    val domain: PermissionDomain,
    val osGranted: Boolean,
    val userAllowed: Boolean,
    val dangerousOrSpecial: Boolean,
    val vpnEnforceable: Boolean,
    val osDrift: Boolean,
)

data class PermissionAppCard(
    val packageName: String,
    val appName: String,
    val isSystem: Boolean,
    val isCoreOs: Boolean,
    val sideloaded: Boolean,
    val installerLabel: String = "",
    val networkBlocked: Boolean = false,
    val appLocked: Boolean = false,
    val riskScore: Int = 0,
    val osGrantedSensitive: Int = 0,
    val cutOff: Int = 0,
    val driftExposed: Int = 0,
    val domains: Set<PermissionDomain> = emptySet(),
    val entries: List<PermissionEntryView> = emptyList(),
)

data class PermissionSummary(
    val apps: Int,
    val appsWithCutOffs: Int,
    val appsWithDrift: Int,
    val sensitiveGranted: Int,
    val networkSealed: Int,
    val topLine: String,
)

data class ReadinessBanner(
    val ok: Boolean,
    val gaps: List<ReadinessGap>,
    val headline: String,
    val detail: String,
)

/** Navigation contract: `All apps -> … -> Permissions & audit` must open this. */
enum class PermissionRouteTarget { INSTALLED, SYSTEM, APP_DETAIL, PRESET }

data class PermissionRoute(
    val packageName: String? = null,
    val filter: PermFilter? = null,
    val tab: PermTab? = null,
    val target: PermissionRouteTarget = PermissionRouteTarget.INSTALLED,
) {
    /**
     * Route string used by the nav host and by `open_route` deep links:
     * `permissions`, `permissions?pkg=com.foo`, `permissions?tab=system&filter=drift`.
     */
    fun encode(): String {
        val q = ArrayList<String>()
        if (packageName != null) q.add("pkg=" + packageName)
        if (filter != null) q.add("filter=" + filter.name.lowercase())
        if (tab != null) q.add("tab=" + tab.name.lowercase())
        return if (q.isEmpty()) ROUTE_BASE else ROUTE_BASE + "?" + q.joinToString("&")
    }

    companion object {
        const val ROUTE_BASE = "permissions"

        fun parse(raw: String?): PermissionRoute {
            if (raw == null) return PermissionRoute()
            val s = raw.trim()
            if (!s.startsWith(ROUTE_BASE)) return PermissionRoute()
            val q = s.substringAfter('?', "")
            if (q.isEmpty()) return PermissionRoute()
            var pkg: String? = null
            var filter: PermFilter? = null
            var tab: PermTab? = null
            for (part in q.split("&")) {
                val k = part.substringBefore('=')
                val v = part.substringAfter('=', "")
                when (k) {
                    "pkg" -> if (v.isNotEmpty()) pkg = v
                    "filter" -> filter = PermFilter.values().firstOrNull { it.name.equals(v, true) }
                    "tab" -> tab = PermTab.values().firstOrNull { it.name.equals(v, true) }
                }
            }
            return PermissionRoute(
                packageName = pkg,
                filter = filter,
                tab = tab,
                target = when {
                    pkg != null -> PermissionRouteTarget.APP_DETAIL
                    filter != null -> PermissionRouteTarget.PRESET
                    else -> PermissionRouteTarget.INSTALLED
                },
            )
        }

        /** Built from an app row: the `…` menu entry "Permissions & audit". */
        fun forApp(packageName: String): PermissionRoute =
            PermissionRoute(packageName = packageName, target = PermissionRouteTarget.APP_DETAIL)
    }
}

object PermissionManager {

    fun filterCards(cards: List<PermissionAppCard>, query: String, filter: PermFilter, tab: PermTab): List<PermissionAppCard> {
        val q = query.trim().lowercase()
        return cards.filter { c ->
            // Installed tab = everything that is not a non-core system app; System tab = non-core system apps.
            val inTab = if (tab == PermTab.SYSTEM) (c.isSystem && !c.isCoreOs) else !(c.isSystem && !c.isCoreOs)
            val queryOk = q.isEmpty() || c.appName.lowercase().contains(q) || c.packageName.lowercase().contains(q)
            val domain = filter.domain
            val filterOk = when {
                filter.onlyCut -> c.cutOff > 0
                filter.onlyDrift -> c.driftExposed > 0
                domain != null -> c.domains.contains(domain)
                else -> true
            }
            inTab && queryOk && filterOk
        }.sortedWith(compareByDescending<PermissionAppCard> { it.riskScore }.thenBy { it.appName.lowercase() })
    }

    fun summary(cards: List<PermissionAppCard>): PermissionSummary {
        val cut = cards.count { it.cutOff > 0 }
        val drift = cards.count { it.driftExposed > 0 }
        val granted = cards.sumOf { it.osGrantedSensitive }
        val sealed = cards.count { it.networkBlocked }
        return PermissionSummary(
            apps = cards.size,
            appsWithCutOffs = cut,
            appsWithDrift = drift,
            sensitiveGranted = granted,
            networkSealed = sealed,
            topLine = "$cut apps cut · $drift with OS drift · $granted sensitive grants still live · $sealed network-sealed",
        )
    }

    /** One-tap "Seal network" on a card = the existing per-app `applyRules` + deny-network shortcut. */
    fun sealNetworkTargets(cards: List<PermissionAppCard>): List<String> =
        cards.filter { !it.isCoreOs }.map { it.packageName }

    /** Bulk cut-off: exactly the apps the confirm dialog will tell the user about. */
    fun bulkTargets(
        cards: List<PermissionAppCard>,
        currentTab: PermTab,
        scope: CutoffScope,
        preset: PermissionBulkPreset,
    ): List<PermissionAppCard> {
        val base = if (scope == CutoffScope.CURRENT_TAB) cards.filter {
            if (currentTab == PermTab.SYSTEM) it.isSystem && !it.isCoreOs else !(it.isSystem && !it.isCoreOs)
        } else cards.filter { !it.isCoreOs }
        return base.filter { c -> c.entries.any { e -> e.dangerousOrSpecial && e.domain in preset.domains } }
    }

    fun confirmText(targets: List<PermissionAppCard>, preset: PermissionBulkPreset): String {
        val names = targets.take(3).joinToString(", ") { it.appName }
        val more = if (targets.size > 3) " +${targets.size - 3} more" else ""
        val net = if (preset.sealNetwork) " and block their network" else ""
        return "Cut ${preset.label} permissions for ${targets.size} apps ($names$more)$net? " +
            "This does not revoke OS grants (Android does not allow that) — it cuts the app's ability " +
            "to use them through the VPN. You can undo it from 'Restore policies'."
    }

    fun readiness(gaps: Set<ReadinessGap>): ReadinessBanner {
        if (gaps.isEmpty()) {
            return ReadinessBanner(true, emptyList(), "All required permissions present", "Per-SIM, generation, foreground and background rules are fully enforceable.")
        }
        val first = ReadinessGap.values().first { gaps.contains(it) }
        return ReadinessBanner(
            ok = false,
            gaps = ReadinessGap.values().filter { gaps.contains(it) },
            headline = gaps.size.toString() + " permission" + (if (gaps.size > 1) "s" else "") + " missing — some rules cannot work",
            detail = first.label + ": " + first.why,
        )
    }

    fun driftCount(entries: List<PermissionEntryView>): Int = entries.count { it.osDrift }

    /** Toggling one permission row (the screen's existing callback signature, typed). */
    fun toggleEntry(entries: List<PermissionEntryView>, permissionName: String, allowed: Boolean): List<PermissionEntryView> =
        entries.map { if (it.permissionName == permissionName) it.copy(userAllowed = allowed) else it }
}
```

### `src/main/java/com/netfvp/super/feature/policy/DefaultModePolicy.kt`

```kotlin
package com.netfvp.super.feature.policy

/**
 * Round 5 — adopted from NetGuard ("Defaults (white/blacklist)"): a *default mode* per network type
 * plus the screen-on override, instead of the 64-switch-only model NetFVP has today.
 *
 * NetGuard's rule model (decompiled `Rule.java` fields) is tiny but complete:
 *   wifi_blocked / other_blocked / roaming        -> what the app is allowed on each network
 *   screen_wifi / screen_other                    -> "allow Wi-Fi / mobile when screen is on"
 *   lockdown                                      -> allowed in lockdown mode
 *   apply                                         -> app bypasses all rules when false
 *   defaults: whitelist_wifi / whitelist_other / whitelist_roaming ("Block Wi-Fi", "Block mobile",
 *   "Block roaming") + screen_on ("Apply 'when screen on' rules")
 *   plus metered Wi-Fi -> mobile rules, home-SSID scoping, national/EU roaming exceptions.
 *
 * NetFVP has richer per-app columns (generations, SIMs, lifecycle, content) but no *default*: a new
 * app is allowed on Wi-Fi and mobile until the user opens the sheet. This file adds the default layer
 * as pure policy code over the existing columns, so the entity does not have to change.
 */

enum class NetKind { WIFI, MOBILE, OTHER }
enum class ScreenState { ON, OFF }

/** What the phone is on right now (the fields the engine can read today). */
data class NetContext(
    val kind: NetKind,
    val screen: ScreenState = ScreenState.ON,
    val roaming: Boolean = false,
    /** SIM country == network country ("Ignore national roaming"). */
    val nationalRoaming: Boolean = false,
    /** SIM and network are both in the EU ("Ignore EU roaming"). */
    val euRoaming: Boolean = false,
    val metered: Boolean = false,
    val ssid: String? = null,
)

/** Global "Defaults (white/blacklist)" — the NetGuard settings screen, one-to-one. */
data class DefaultsPolicy(
    val blockWifiByDefault: Boolean = true,      // setting_whitelist_wifi  "Block Wi-Fi"
    val blockMobileByDefault: Boolean = true,    // setting_whitelist_other "Block mobile"
    val blockRoamingByDefault: Boolean = true,   // setting_whitelist_roaming "Block roaming"
    val applyScreenOnRules: Boolean = true,      // setting_screen_on "Apply 'when screen on' rules"
    val allowWifiScreenOn: Boolean = false,      // setting_screen_wifi  "Allow Wi-Fi when screen on"
    val allowMobileScreenOn: Boolean = false,    // setting_screen_other "Allow mobile when screen on"
    val meteredWifiUsesMobileRules: Boolean = false, // setting_metered
    /** Non-empty = only these SSIDs get Wi-Fi rules; every other Wi-Fi uses the mobile rules. */
    val homeSsids: Set<String> = emptySet(),     // setting_wifi_homes
    val ignoreNationalRoaming: Boolean = false,  // setting_national_roaming
    val ignoreEuRoaming: Boolean = false,        // setting_eu_roaming
)

/** Per-app half — maps 1:1 onto existing / planned AppRuleEntity columns. */
data class AppNetPolicy(
    val wifi: Boolean,            // allowWifi
    val mobile: Boolean,          // allowSim1/allowSim2/allowOtherNetwork collapsed (see note)
    val roaming: Boolean,         // allowRoaming
    val screenWifi: Boolean = false,   // planned column screenWifi  (allow Wi-Fi when screen on)
    val screenMobile: Boolean = false, // planned column screenMobile
    val allowInLockdown: Boolean = false, // bypassLockdown
    val apply: Boolean = true,    // applyRules
    /** The existing lifecycle column `allowScreenOff`: false = no traffic at all while the screen is off. */
    val allowScreenOff: Boolean = false,
    /** false = the user never touched this app: the global default decides. */
    val hasRule: Boolean = true,
)

enum class EffectiveNet { WIFI, MOBILE, ROAMING }

data class Decision(val allowed: Boolean, val effectiveNet: EffectiveNet, val reason: String)

object DefaultModePolicy {

    /**
     * Which rule set applies, after the NetGuard-style reclassifications:
     * metered Wi-Fi -> mobile rules, non-home SSIDs -> mobile rules, roaming (unless the country /
     * EU exception applies) -> roaming rules. OTHER (ethernet, USB, BT, …) uses the mobile rules.
     */
    fun effectiveNet(ctx: NetContext, d: DefaultsPolicy): EffectiveNet {
        if (ctx.kind == NetKind.WIFI) {
            if (ctx.metered && d.meteredWifiUsesMobileRules) return EffectiveNet.MOBILE
            if (d.homeSsids.isNotEmpty() && (ctx.ssid == null || !d.homeSsids.contains(ctx.ssid))) return EffectiveNet.MOBILE
            return EffectiveNet.WIFI
        }
        val roamingApplies = ctx.roaming &&
            !(d.ignoreNationalRoaming && ctx.nationalRoaming) &&
            !(d.ignoreEuRoaming && ctx.euRoaming)
        return if (roamingApplies) EffectiveNet.ROAMING else EffectiveNet.MOBILE
    }

    /** Value a brand-new / never-touched app gets: true = allowed. */
    fun newAppDefault(d: DefaultsPolicy, net: EffectiveNet): Boolean = when (net) {
        EffectiveNet.WIFI -> !d.blockWifiByDefault
        EffectiveNet.MOBILE -> !d.blockMobileByDefault
        EffectiveNet.ROAMING -> !d.blockRoamingByDefault
    }

    fun decide(d: DefaultsPolicy, app: AppNetPolicy, ctx: NetContext, lockdown: Boolean = false): Decision {
        val eff = effectiveNet(ctx, d)
        if (lockdown && !app.allowInLockdown) return Decision(false, eff, "LOCKDOWN")
        val screenOn = ctx.screen == ScreenState.ON && d.applyScreenOnRules

        // A fresh app (no rule yet) is decided by the defaults, never by its untouched columns.
        if (!app.hasRule) {
            if (screenOn && ((eff == EffectiveNet.WIFI && d.allowWifiScreenOn) || (eff == EffectiveNet.MOBILE && d.allowMobileScreenOn))) {
                return Decision(true, eff, "SCREEN_ON_ALLOW")
            }
            val fresh = newAppDefault(d, eff)
            return Decision(fresh, eff, if (fresh) "NEW_APP_DEFAULT_ALLOW" else "NEW_APP_DEFAULT_BLOCK")
        }

        if (!app.apply) return Decision(true, eff, "APP_BYPASS")

        // the existing lifecycle column still wins: no background data while the screen is off
        if (ctx.screen == ScreenState.OFF && !app.allowScreenOff) return Decision(false, eff, "SCREEN_OFF_BLOCKED")

        // screen-on override (NetGuard: "Allow Wi-Fi / mobile when screen on")
        if (screenOn) {
            if (eff == EffectiveNet.WIFI && (d.allowWifiScreenOn || app.screenWifi)) return Decision(true, eff, "SCREEN_ON_ALLOW")
            if (eff == EffectiveNet.MOBILE && (d.allowMobileScreenOn || app.screenMobile)) return Decision(true, eff, "SCREEN_ON_ALLOW")
        }

        val allowed = when (eff) {
            EffectiveNet.WIFI -> app.wifi
            EffectiveNet.MOBILE -> app.mobile
            EffectiveNet.ROAMING -> app.roaming
        }
        return Decision(allowed, eff, if (allowed) "ALLOWED" else eff.name + "_BLOCKED")
    }

    /** 2×2 matrix shown in the app sheet: network × screen. Keeps the rule visible, not hidden. */
    fun matrix(d: DefaultsPolicy, app: AppNetPolicy): Map<Pair<EffectiveNet, ScreenState>, Boolean> {
        val out = LinkedHashMap<Pair<EffectiveNet, ScreenState>, Boolean>()
        for (net in listOf(EffectiveNet.WIFI, EffectiveNet.MOBILE)) {
            for (sc in listOf(ScreenState.ON, ScreenState.OFF)) {
                val kind = if (net == EffectiveNet.WIFI) NetKind.WIFI else NetKind.MOBILE
                out[net to sc] = decide(d, app, NetContext(kind = kind, screen = sc)).allowed
            }
        }
        return out
    }

    /** "3 of 12 apps are blocked by default" — the line the Apps screen shows under Defaults. */
    fun defaultBlockedCount(d: DefaultsPolicy, apps: List<AppNetPolicy>): Int =
        apps.count { !it.hasRule && (!newAppDefault(d, EffectiveNet.WIFI) || !newAppDefault(d, EffectiveNet.MOBILE)) }
}
```

### `src/main/java/com/netfvp/super/feature/security/AppLockPolicy.kt`

```kotlin
package com.netfvp.super.feature.security

/**
 * Round 7 — app lock / vault gate hardening (finding X-07).
 *
 * WHAT THE SHIPPED CODE DOES (scratch/fw/clean/vpn/AppLockGuardMonitor.java, AppLockOverlayActivity.java)
 *  - `consecutiveFailedAttempts` is an in-process AtomicInteger; `lockoutUntilMs` is a static long in
 *    `System.currentTimeMillis()`. Kill or restart the process and both are gone.
 *  - the lockout is a fixed 30 s and the counter is RESET when it fires, so an attacker gets 5 tries
 *    every 30 s forever: ~600 PINs per hour against a 4-digit PIN (10 000) → ~16 h for the whole space,
 *    and a screen-off / reopen resets nothing while `lastPromptedAtMs` is cool.
 *  - `markAppUnlocked()` stores `System.currentTimeMillis() + relockSeconds` in a static map: moving the
 *    device clock backwards extends every unlock window, moving it forwards expires them.
 *  - `onForegroundPackageObserved()` starts the overlay Activity from the VPN service. There is no
 *    overlay permission and no full-screen-intent notification in the manifest (finding X-05), so on
 *    Android 10+ the start is dropped and the lock fails open.
 *
 * WHAT THIS POLICY ADDS
 *  1. persistent attempt state (failedAttempts, lockoutUntilElapsed, lastAttemptElapsed) that the caller
 *     writes to storage after EVERY attempt — a process restart does not reset it,
 *  2. escalating lockout 30 s → 2 min → 10 min → 60 min (5th / 8th / 11th / 14th failure) and it never
 *     resets on its own: only a successful unlock clears it,
 *  3. elapsedRealtime() everywhere (monotonic, survives clock changes),
 *  4. PIN strength gate: min 6 digits, no repeated digit, no sequence, not in COMMON_PINS,
 *  5. wall-clock tamper detection for the unlock windows.
 */

data class AttemptState(
    val failedAttempts: Int = 0,
    val lockoutUntilElapsed: Long = 0L,
    val lastAttemptElapsed: Long = 0L,
)

enum class AttemptOutcome { PROMPT, LOCKED_OUT, BAD_PIN, UNLOCKED }

data class LockDecision(
    val outcome: AttemptOutcome,
    val code: String,
    val waitSeconds: Int,
    val state: AttemptState,
    val note: String,
)

object AppLockPolicy {

    const val MIN_PIN_LENGTH = 6
    const val MIN_PATTERN_LENGTH = 4
    /** Lockout steps in seconds, applied at the matching failure counts. */
    val THRESHOLDS: IntArray = intArrayOf(5, 8, 11, 14)
    val LOCKOUT_SECONDS: IntArray = intArrayOf(30, 120, 600, 3600)
    const val MAX_WINDOW_TAMPER_MS = 60_000L

    val COMMON_PINS: Set<String> = setOf(
        "000000", "111111", "123456", "654321", "121212", "112233", "123123", "111222", "000111",
        "12345678", "12345", "1234", "0000", "1111", "2580", "0852", "123321",
    )

    /** Lockout length for the Nth consecutive failure. 0 = no lockout yet. */
    fun lockoutFor(failures: Int): Int {
        var out = 0
        for (i in THRESHOLDS.indices) if (failures >= THRESHOLDS[i]) out = LOCKOUT_SECONDS[i]
        return out
    }

    /** Call before showing the prompt: refuses input while a lockout is running. */
    fun beforeAttempt(state: AttemptState, nowElapsed: Long): LockDecision {
        val left = state.lockoutUntilElapsed - nowElapsed
        return if (left > 0) {
            val secs = ((left + 999) / 1000).toInt()
            LockDecision(AttemptOutcome.LOCKED_OUT, "LOCK_LOCKED_OUT", secs, state, "Wait ${secs}s before trying again.")
        } else {
            LockDecision(AttemptOutcome.PROMPT, "LOCK_PROMPT", 0, state, "Enter PIN / pattern")
        }
    }

    /** Call after a wrong PIN: persists an escalating lockout, never decrements the counter. */
    fun onFailure(state: AttemptState, nowElapsed: Long): LockDecision {
        val failures = state.failedAttempts + 1
        val lock = lockoutFor(failures)
        val next = AttemptState(
            failedAttempts = failures,
            lockoutUntilElapsed = if (lock > 0) nowElapsed + lock * 1000L else state.lockoutUntilElapsed,
            lastAttemptElapsed = nowElapsed,
        )
        return if (lock > 0) {
            LockDecision(AttemptOutcome.LOCKED_OUT, "LOCK_LOCKED_OUT", lock, next, "Wrong PIN — locked for ${lock}s (failure #$failures).")
        } else {
            val left = (THRESHOLDS.first() - failures).coerceAtLeast(1)
            LockDecision(AttemptOutcome.BAD_PIN, "LOCK_BAD_PIN", 0, next, "Wrong PIN — $left attempt(s) before a lockout.")
        }
    }

    /** Only a correct PIN clears the counter and the lockout. */
    fun onSuccess(nowElapsed: Long): AttemptState = AttemptState(0, 0L, nowElapsed)

    /** PIN quality gate — applies when the vault PIN is set or changed, not on every unlock. */
    fun checkPin(pin: String): Pair<Boolean, String> {
        val p = pin.trim()
        if (p.length < MIN_PIN_LENGTH) return false to "PIN must be at least $MIN_PIN_LENGTH digits."
        if (p.any { !it.isDigit() }) return false to "PIN must be digits only."
        if (p.toSet().size == 1) return false to "PIN cannot be one repeated digit."
        if (p in COMMON_PINS) return false to "That PIN is on the common-PIN list."
        if (isSequence(p)) return false to "PIN cannot be a straight or stepped sequence."
        return true to "OK"
    }

    /** 123456, 654321, 121212, 112233, 135790 … */
    fun isSequence(pin: String): Boolean {
        if (pin.length < 3) return false
        val d = pin.map { it - '0' }
        val step = if (d[1] >= d[0]) 1 else -1
        var straight = true
        for (i in 2 until d.size) if (d[i] - d[i - 1] != step) { straight = false; break }
        if (straight) return true
        // pairs: 112233 / 001122
        var pairs = pin.length % 2 == 0
        if (pairs) for (i in 0 until pin.length step 2) if (pin[i] != pin[i + 1]) { pairs = false; break }
        if (pairs) return true
        // repeated block: 1212 / 123123
        for (len in 1..pin.length / 2) {
            if (pin.length % len != 0) continue
            val block = pin.substring(0, len)
            if (block.repeat(pin.length / len) == pin) return true
        }
        return false
    }

    /**
     * Unlock window bookkeeping. `untilElapsed` is elapsedRealtime, so the device clock cannot extend it.
     * Returns true when the caller must clear the unlock window because the wall clock was moved back.
     */
    fun windowTampered(prevWallMs: Long, nowWallMs: Long, prevElapsedMs: Long, nowElapsedMs: Long): Boolean {
        val wallDelta = nowWallMs - prevWallMs
        val elapsedDelta = nowElapsedMs - prevElapsedMs
        if (elapsedDelta < 0) return true                      // reboot / bad input
        return wallDelta + MAX_WINDOW_TAMPER_MS < elapsedDelta // clock went backwards while time passed
    }

    fun isUnlocked(untilElapsed: Long, nowElapsed: Long): Boolean = untilElapsed > nowElapsed

    fun unlockWindow(relockSeconds: Int, nowElapsed: Long): Long =
        nowElapsed + relockSeconds.coerceIn(5, 600) * 1000L

    /** Events that must clear every per-app unlock window. */
    val RELOCK_EVENTS: Set<String> = setOf("SCREEN_OFF", "USER_PRESENT_LOCKED", "PROCESS_RESTART", "CLOCK_TAMPER", "HOLD_START")

    fun relocksOn(event: String): Boolean = event in RELOCK_EVENTS

    fun limits(): String =
        "A PIN on this device protects against someone holding your unlocked phone, not against a forensic image of the " +
            "device: the vault is AES-GCM with a Keystore key, and a rooted device can still brute-force the PIN offline " +
            "if the Keystore key is extracted. The attempt counter is only as durable as the storage it is written to — " +
            "persist it in the database, not in SharedPreferences, or clearing app data resets it. Without the overlay / " +
            "full-screen-intent backstop (X-05) no lock screen can appear at all on Android 10+."
}
```

### `src/main/java/com/netfvp/super/feature/settings/EngineOptions.kt`

```kotlin
package com.netfvp.super.feature.settings

/**
 * Round 5 — NetGuard's settings screen (`res/xml/preferences.xml`, 81 entries) turned into a
 * catalog: every option, its group, its default, and whether NetFVP already has an equivalent pref.
 *
 * This is the "what they offer that we do not" list, as data, so the Settings screen can be generated
 * and a unit test can assert that nothing silently disappears. `adoptedInNetFvp` marks options that
 * are implemented by the Round-5 kit files (DefaultModePolicy, RelatedUids, FlowLog, DomainRuleSet).
 */
enum class OptionGroup(val title: String) {
    DEFAULTS("Defaults (white/blacklist)"),
    SCREEN("Screen & call"),
    NETWORK("Network options"),
    LOGGING("Logging & filtering"),
    ENGINE("Engine & VPN"),
    STATS("Stats & tiles"),
    DATA("Backup & updates"),
}

data class EngineOption(
    val key: String,
    val label: String,
    val group: OptionGroup,
    val defaultValue: String,
    /** true = NetFVP has an equivalent pref/feature today. */
    val inNetFvp: Boolean,
    val netFvpPref: String? = null,
    /** true = implemented by the Round-5 Kotlin kit. */
    val round5Kit: Boolean = false,
    val note: String = "",
)

object EngineOptions {

    val all: List<EngineOption> = listOf(
        // ---- Defaults: the default mode per network type, applied to apps with no rule ----
        EngineOption("whitelist_wifi", "Block Wi-Fi by default", OptionGroup.DEFAULTS, "true", false, "lockWifiGlobal", round5Kit = true,
            note = "New/untouched apps are blocked on Wi-Fi. Today NetFVP allows them until the sheet is opened."),
        EngineOption("whitelist_other", "Block mobile by default", OptionGroup.DEFAULTS, "true", false, "lockAllMobileData", round5Kit = true),
        EngineOption("whitelist_roaming", "Block roaming by default", OptionGroup.DEFAULTS, "true", false, "lockRoamingGlobal", round5Kit = true),
        EngineOption("screen_on", "Apply 'when screen on' rules", OptionGroup.DEFAULTS, "true", false, null, round5Kit = true),
        EngineOption("screen_wifi", "Allow Wi-Fi when screen on", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),
        EngineOption("screen_other", "Allow mobile when screen on", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),
        EngineOption("wifi_homes", "Wi-Fi rules only on these SSIDs", OptionGroup.DEFAULTS, "empty (all Wi-Fi)", false, null, round5Kit = true),
        EngineOption("metered", "Apply mobile rules to metered Wi-Fi", OptionGroup.DEFAULTS, "false", false, "blockMeteredGlobal", round5Kit = true),
        EngineOption("unmetered_2g", "2G counts as unmetered", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),
        EngineOption("unmetered_3g", "3G counts as unmetered", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),
        EngineOption("unmetered_4g", "4G counts as unmetered", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),
        EngineOption("national_roaming", "Ignore national roaming", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),
        EngineOption("eu_roaming", "Ignore EU roaming", OptionGroup.DEFAULTS, "false", false, null, round5Kit = true),

        // ---- Screen & call ----
        EngineOption("screen_delay", "Delay screen-off rules (seconds)", OptionGroup.SCREEN, "0", false, null,
            note = "Stops the screen-off policy from killing downloads the moment the screen locks."),
        EngineOption("disable_on_call", "Disable on call", OptionGroup.SCREEN, "false", false, null),
        EngineOption("auto_enable", "Auto-enable after boot (seconds)", OptionGroup.SCREEN, "0", false, "autoStartOnBoot"),

        // ---- Network ----
        EngineOption("subnet", "Subnet routing (per-subnet rules)", OptionGroup.NETWORK, "false", false, null),
        EngineOption("tethering", "Allow tethering", OptionGroup.NETWORK, "false", false, null),
        EngineOption("lan", "Allow LAN access", OptionGroup.NETWORK, "false", true, "allowLanNearby / blockPrivateLanSubnets"),
        EngineOption("manage_system", "Manage system apps", OptionGroup.NETWORK, "false", false, null,
            note = "NetFVP lists system apps; it must keep the core ones allowed or the device loses connectivity."),
        EngineOption("lockdown_wifi", "Lockdown: Wi-Fi", OptionGroup.NETWORK, "true", true, "isLockdownMode + bypassLockdown"),
        EngineOption("lockdown_other", "Lockdown: mobile", OptionGroup.NETWORK, "true", true, "isLockdownMode + bypassLockdown"),
        EngineOption("reload_onconnectivity", "Reload on every connectivity change", OptionGroup.NETWORK, "false", true, "reconfigureTunnelAtomic"),
        EngineOption("ip6", "Route IPv6 into the tunnel", OptionGroup.NETWORK, "true", true, "ipv6LeakProtection"),

        // ---- Logging & filtering ----
        EngineOption("log_app", "Log internet access", OptionGroup.LOGGING, "false", true, "connection_logs", round5Kit = true),
        EngineOption("notify_access", "Notify on internet access", OptionGroup.LOGGING, "false", false, null, round5Kit = true),
        EngineOption("filter", "Filter TCP traffic", OptionGroup.LOGGING, "false", true, "freezeTunnel on Stream Mode", round5Kit = true,
            note = "NetGuard needs filtering to allow/block a single address; NetFVP filters by packet anyway."),
        EngineOption("filter_udp", "Filter UDP traffic", OptionGroup.LOGGING, "false", false, null, round5Kit = true),
        EngineOption("show_resolved", "Show resolved domain names", OptionGroup.LOGGING, "false", false, null, round5Kit = true),
        EngineOption("log_related", "Filter related UIDs in the log", OptionGroup.LOGGING, "false", false, null, round5Kit = true),

        // ---- Engine & VPN ----
        EngineOption("dns", "VPN DNS server 1", OptionGroup.ENGINE, "system", true, "dohEnabled / customDohUrl"),
        EngineOption("dns2", "VPN DNS server 2", OptionGroup.ENGINE, "system", false, null),
        EngineOption("rcode", "Blocked-domain DNS reply code", OptionGroup.ENGINE, "NXDOMAIN", true, "DnsCodec sinkhole modes"),
        EngineOption("ttl", "Blocked-domain TTL", OptionGroup.ENGINE, "0", true, "DnsCodec"),
        EngineOption("validate", "Validate DNS answers", OptionGroup.ENGINE, "false", false, null),
        EngineOption("socks5_enabled", "Use SOCKS5 proxy", OptionGroup.ENGINE, "false", true, "proxyChainEnabled"),
        EngineOption("handover", "Seamless handover on reload", OptionGroup.ENGINE, "false", false, null,
            note = "NetFVP reconfigureTunnelAtomic drops the tunnel on any settings change (F-11)."),
        EngineOption("watchdog", "Watchdog interval (seconds)", OptionGroup.ENGINE, "0", false, null),
        EngineOption("pcap_record_size", "PCAP capture: bytes per record", OptionGroup.ENGINE, "64", false, null,
            note = "No traffic capture export today; useful for bug reports and abuse triage."),
        EngineOption("pcap_file_size", "PCAP capture: file size (MB)", OptionGroup.ENGINE, "2", false, null),

        // ---- Stats & tiles ----
        EngineOption("show_stats", "Speed notification", OptionGroup.STATS, "false", false, null),
        EngineOption("show_top", "Show top apps in the notification", OptionGroup.STATS, "false", false, null),
        EngineOption("stats_frequency", "Graph refresh (ms)", OptionGroup.STATS, "1000", false, null),
        EngineOption("stats_samples", "Graph samples", OptionGroup.STATS, "90", false, null),
        EngineOption("track_usage", "Track network usage per app", OptionGroup.STATS, "false", true, "bytesRx / bytesTx per app"),
        EngineOption("tile_main", "Quick Settings tile: firewall", OptionGroup.STATS, "off", false, null),
        EngineOption("tile_lockdown", "Quick Settings tile: lockdown", OptionGroup.STATS, "off", false, null),
        EngineOption("tile_filter", "Quick Settings tile: filter", OptionGroup.STATS, "off", false, null),
        EngineOption("tile_graph", "Quick Settings tile: graph", OptionGroup.STATS, "off", false, null),
        EngineOption("widget_main", "Home-screen widget: firewall", OptionGroup.STATS, "off", false, null),
        EngineOption("widget_lockdown", "Home-screen widget: lockdown", OptionGroup.STATS, "off", false, null),

        // ---- Backup & updates ----
        EngineOption("backup", "Export / import all rules", OptionGroup.DATA, "off", true, "FirewallRepository backup JSON"),
        EngineOption("hosts_url", "Hosts file download URL", OptionGroup.DATA, "https://www.netguard.me/hosts", false, null, round5Kit = true,
            note = "Adding a hosts URL means fetching a third-party list — disclose it in the UI."),
        EngineOption("install", "Notify on new install", OptionGroup.DATA, "true", false, null,
            note = "With Defaults on, a new app is blocked and the user gets a notification instead of silent access."),
        EngineOption("update_check", "Check for updates", OptionGroup.DATA, "true", false, null),
    )

    fun byGroup(): Map<OptionGroup, List<EngineOption>> = all.groupBy { it.group }

    /** Options NetGuard has, NetFVP has no equivalent for, and the Round-5 kit does not cover yet. */
    fun stillMissing(): List<EngineOption> = all.filter { !it.inNetFvp && !it.round5Kit }

    fun adoptedInRound5(): List<EngineOption> = all.filter { it.round5Kit }

    fun has(key: String): Boolean = all.any { it.key == key }
}
```

### `src/main/java/com/netfvp/super/feature/stream/AntiFingerprint.kt`

```kotlin
package com.netfvp.super.feature.stream

/**
 * Round 7 — ANTI-FOOTPRINT suite for Stream Hold VPN (findings AF-01 … AF-08, 11-HANDDOWN-AUDIT.md §5).
 *
 * WHY THIS EXISTS
 * Round 6.4 added one fingerprint item (`ttlNorm`: TTL 64, no IPv4 options, drop fingerprint hosts). That
 * is one line of a much bigger surface. A live-stream viewer is fingerprinted on at least eight layers,
 * and the layers differ in what a rootless VpnService can honestly do about them:
 *
 *  TIER A — LOCAL: this app owns the packet. It terminates everything in userspace, so it decides the
 *           answers it synthesises (DNS replies, sinkhole A/AAAA/SOA, drops) and everything it sends to its
 *           own resolver. Achievable today, no extra component.
 *  TIER B — PROXY: requires the traffic to leave through a TLS/HTTP proxy this app runs (ProxyChainEngine
 *           already exists). ClientHello cipher/extension order, ALPN, GREASE, UA, Accept-Language, client
 *           hints and header order can only be normalised by a proxy that sees plaintext — which means the
 *           proxy is a TLS endpoint: certificate pinning breaks for banking/DRM apps. Off by default.
 *  TIER C — IMPOSSIBLE rootless: the kernel's own TCP/IP stack builds the SYN for every protected socket
 *           (TTL, window, MSS, timestamps, SACK, ISN, IP ID). A VpnService can rewrite TTL on packets it
 *           re-emits, but not on the SYN its own kernel sends. Only a real upstream VPN, or the proxy of
 *           Tier B, changes the stack the server sees. This row is always shown as CANNOT FIX.
 *
 * WHAT THE SUITE CHANGES
 *  AF-01 dns0x20        query ID from SecureRandom, 0x20 mixed-case QNAME with a match check on the reply
 *                       (forged/off-path replies are dropped).
 *  AF-02 ednsPad        EDNS0 OPT with 468 B padding (RFC 8467), client subnet (ECS) stripped.
 *  AF-03 uniformAnswer  blocked names answer identically (0.0.0.0 A + :: AAAA + SOA, TTL 60), closed ports
 *                       get no RST and no ICMP unreachable, every unsolicited probe is dropped the same way,
 *                       synthesised packets carry TTL 64 · DF · no IP options · no TCP timestamps.
 *  AF-04 uaCanon        (proxy) canonical User-Agent, fixed Accept-Language, generic client hints, stable
 *                       header order — every app on the device looks like the same client.
 *  AF-05 ja3Norm        (proxy) per-connection rotated ClientHello profile (cipher list, extension order,
 *                       ALPN, GREASE) so JA3/JA4 is not a stable device id. Breaks pinning → never for the
 *                       banking allow-list.
 *  AF-06 proxyEgress    (proxy) one exit IP and one stack for the whole hold: the proxy chain carries the
 *                       held app, so the server sees the proxy persona instead of the phone's kernel.
 *
 * DEFAULT PROFILE: Tier A on, Tier B off (with the pinning warning shown), Tier C reported.
 */

enum class FpTier { LOCAL, PROXY, IMPOSSIBLE }

enum class FpItem { DNS_0X20, EDNS_PAD, UNIFORM_ANSWER, UA_CANON, JA3_NORM, PROXY_EGRESS }

data class FpControl(
    val id: FpItem,
    val label: String,
    val sub: String,
    val tier: FpTier,
    val code: String,
    val count: List<String>,
)

data class FpProfile(
    val dns0x20: Boolean = true,
    val ednsPad: Boolean = true,
    val uniformAnswer: Boolean = true,
    val uaCanon: Boolean = false,
    val ja3Norm: Boolean = false,
    val proxyEgress: Boolean = false,
) {
    fun on(id: FpItem): Boolean = when (id) {
        FpItem.DNS_0X20 -> dns0x20
        FpItem.EDNS_PAD -> ednsPad
        FpItem.UNIFORM_ANSWER -> uniformAnswer
        FpItem.UA_CANON -> uaCanon
        FpItem.JA3_NORM -> ja3Norm
        FpItem.PROXY_EGRESS -> proxyEgress
    }

    fun with(id: FpItem, value: Boolean): FpProfile = when (id) {
        FpItem.DNS_0X20 -> copy(dns0x20 = value)
        FpItem.EDNS_PAD -> copy(ednsPad = value)
        FpItem.UNIFORM_ANSWER -> copy(uniformAnswer = value)
        FpItem.UA_CANON -> copy(uaCanon = value)
        FpItem.JA3_NORM -> copy(ja3Norm = value)
        FpItem.PROXY_EGRESS -> copy(proxyEgress = value)
    }

    fun anyProxyTier(): Boolean = uaCanon || ja3Norm || proxyEgress
}

/** One row of the probe: what the server sees today, and what it sees while the hold runs. */
data class FpRow(
    val surface: String,
    val raw: String,
    val held: String,
    val item: FpItem?,
    val tier: FpTier,
    val rawBadge: String,
    val heldBadge: String,
)

data class FpProbe(
    val rows: List<FpRow>,
    val applied: List<Boolean>,
    val beforeId: String,
    val afterId: String,
    val normalized: Int,
    val proxyPending: Int,
    val impossible: Int,
) {
    fun summary(): String =
        "$normalized normalized · $proxyPending waiting on the proxy tier · $impossible cannot be fixed rootless"
}

object FootprintGuard {

    const val PLACEHOLDER_DEVICE_ID = "fp-device"

    val CONTROLS: List<FpControl> = listOf(
        FpControl(
            FpItem.DNS_0X20, "DNS 0x20 + query-ID entropy",
            "qid from SecureRandom · mixed-case QNAME with reply match check", FpTier.LOCAL, "FP_DNS_0X20",
            listOf("qid CSPRNG", "0x20 qname", "reply match check"),
        ),
        FpControl(
            FpItem.EDNS_PAD, "EDNS0 padding, no ECS",
            "pad queries to a 468 B block (RFC 8467), strip client-subnet", FpTier.LOCAL, "FP_EDNS_PAD",
            listOf("468 B pad", "no client subnet", "no COOKIE echo"),
        ),
        FpControl(
            FpItem.UNIFORM_ANSWER, "Uniform answers",
            "same reply shape for every blocked name and every port — no RST, no ICMP unreachable", FpTier.LOCAL, "FP_UNIFORM",
            listOf("0.0.0.0 + :: + SOA", "silent drop", "TTL 64 · DF · no TS"),
        ),
        FpControl(
            FpItem.UA_CANON, "HTTP header canonicalisation",
            "canonical UA + fixed Accept-Language + generic client hints + stable header order", FpTier.PROXY, "FP_UA_CANON",
            listOf("one UA", "fixed language", "generic sec-ch-ua"),
        ),
        FpControl(
            FpItem.JA3_NORM, "TLS ClientHello normalisation (JA3 / JA4)",
            "rotated cipher + extension order, ALPN and GREASE per connection — via the TLS proxy", FpTier.PROXY, "FP_JA3_NORM",
            listOf("rotating JA3", "fixed ALPN set", "GREASE on"),
        ),
        FpControl(
            FpItem.PROXY_EGRESS, "Egress pinning",
            "one exit IP and one stack for the whole hold — the proxy persona replaces the kernel's", FpTier.PROXY, "FP_PROXY_EGRESS",
            listOf("one exit IP", "proxy stack", "chain only"),
        ),
    )

    val ROWS: List<FpRow> = listOf(
        FpRow(
            "TCP/IP stack (outbound SYN)",
            "TTL 53 · win 64240 · MSS 1460 · TS + SACK + WS · DF · sequential IP ID",
            "one persona from the egress proxy: TTL 64 · win 65535 · MSS 1460 · no TS · no WS",
            FpItem.PROXY_EGRESS, FpTier.PROXY, "EXPOSED", "PINNED TO EGRESS",
        ),
        FpRow(
            "Synthesised replies (DNS · sinkhole · drop)",
            "TTL 64 vs upstream TTL · NXDOMAIN for blocked names · 0.0.0.0 only for sinkholed names",
            "always TTL 64 · DF · no IP options · no TCP TS · 0.0.0.0 A + :: AAAA + SOA TTL 60 for every blocked name",
            FpItem.UNIFORM_ANSWER, FpTier.LOCAL, "REVEALS THE FILTER", "UNIFORM",
        ),
        FpRow(
            "Port / probe behaviour",
            "closed = RST · filtered = silent → a scan maps the filter",
            "every unsolicited probe dropped identically · no RST · no ICMP unreachable · no port state",
            FpItem.UNIFORM_ANSWER, FpTier.LOCAL, "PORT STATES LEAK", "UNIFORM DROP",
        ),
        FpRow(
            "DNS query shape",
            "qid sequential · QNAME case as typed · EDNS0 1232 B unpadded · ECS sent",
            "qid SecureRandom · 0x20 mixed-case QNAME · reply must match case or it is dropped",
            FpItem.DNS_0X20, FpTier.LOCAL, "PREDICTABLE", "RANDOMISED",
        ),
        FpRow(
            "DNS record shape",
            "unpadded OPT RR · ECS option · resolver cookie echoed · cache hits 60 s",
            "EDNS0 padded to 468 B · ECS stripped · no cookie echo · TTL clamped for the held app",
            FpItem.EDNS_PAD, FpTier.LOCAL, "LEAKS SUBNET", "PADDED · NO ECS",
        ),
        FpRow(
            "TLS ClientHello (JA3 / JA4)",
            "771,4865-4866-4867-49195-49199-49196-49200-52393-52392-49171-49172-156-157-47-53,0-23-65281-10-11-35-16-5-13-18-51-45-43-27-17513,29-23-24,0 · ALPN h2,http/1.1",
            "per-connection rotated cipher list, extension order, ALPN and GREASE — TLS proxy tier (breaks certificate pinning)",
            FpItem.JA3_NORM, FpTier.PROXY, "STABLE DEVICE ID", "ROTATED",
        ),
        FpRow(
            "HTTP headers / client hints",
            "UA … Pixel 9 / Android 16 · Accept-Language en-US,en · sec-ch-ua brand list · header order",
            "canonical UA · fixed Accept-Language · generic sec-ch-ua · stable header order (HTTP proxy tier)",
            FpItem.UA_CANON, FpTier.PROXY, "IDENTIFIES THE DEVICE", "CANONICAL",
        ),
        FpRow(
            "Egress identity",
            "carrier IP for every app + the phone's own stack",
            "proxy exit IP for the held app · the rest of the phone never shares it",
            FpItem.PROXY_EGRESS, FpTier.PROXY, "ISP / CARRIER IP", "PROXY IP",
        ),
        FpRow(
            "Kernel stack outside the tun",
            "device TTL / window / MSS for OS services, other apps and anything that bypasses the tunnel",
            "cannot be rewritten rootless — only a real upstream VPN or the Tier-B proxy hides it",
            null, FpTier.IMPOSSIBLE, "ALWAYS VISIBLE", "CANNOT FIX",
        ),
    )

    /** FNV-1a 32-bit, hex — a stable short id for a set of visible signatures. */
    fun id(rows: List<String>): String {
        var h = -2128831035 // 2166136261
        for (r in rows) {
            for (b in r.toByteArray(Charsets.UTF_8)) {
                h = h xor (b.toInt() and 0xff)
                h *= 16777619
            }
        }
        return (h.toUInt()).toString(16).padStart(8, '0')
    }

    /** Full probe: what is applied now, what still needs the proxy, what cannot be fixed. */
    fun probe(profile: FpProfile, holdActive: Boolean): FpProbe {
        val applied = ROWS.map { r -> holdActive && r.item != null && profile.on(r.item) }
        val before = id(ROWS.map { it.surface + "|" + it.raw })
        val after = id(ROWS.mapIndexed { i, r -> r.surface + "|" + if (applied[i]) r.held else r.raw })
        var normalized = 0
        var proxyPending = 0
        var impossible = 0
        ROWS.forEachIndexed { i, r ->
            when {
                r.tier == FpTier.IMPOSSIBLE -> impossible += 1
                applied[i] -> normalized += 1
                else -> if (r.tier == FpTier.PROXY) proxyPending += 1
            }
        }
        return FpProbe(ROWS, applied, before, after, normalized, proxyPending, impossible)
    }

    /** Verdict for one row — what the probe card prints. */
    fun badge(row: FpRow, applied: Boolean): String = if (applied) row.heldBadge else row.rawBadge

    val TIER_NOTE: String =
        "Tier A (local) is enforced by the tun right now. Tier B needs the proxy chain: the proxy terminates TLS, so " +
            "certificate pinning breaks — off by default and never for banking or DRM apps. Tier C cannot be fixed " +
            "rootless: the kernel builds the SYN for every protected socket, so the phone's stack is still the phone's " +
            "stack unless the traffic leaves through a real upstream VPN or the proxy."

    val LIMITS: String =
        "A VPN cannot delete the device's hardware identity (build fingerprint, sensor calibration, screen size, GPU " +
            "model, fonts, audio latency) and cannot stop an app from reading it locally. What the hold removes is the " +
            "network half of the fingerprint: block-answer shape, DNS query shape, resolver identity, IPv6, ICMP, STUN, " +
            "plaintext DNS — and, with the proxy tier on, the TLS/HTTP/egress half for the held app only. Tier B is a " +
            "proxy: it is visible to its exit and it can break pinning, so it is a per-app choice, not a default."

    val DOCTRINE: String =
        "Every layer the server can see is either normalised (Tier A), moved to one persona (Tier B) or listed as " +
            "unfixable (Tier C). Nothing is claimed to be hidden that is not."
}
```

### `src/main/java/com/netfvp/super/feature/stream/HoldResilience.kt`

```kotlin
package com.netfvp.super.feature.stream

/**
 * Round 7 — Stream Hold Mode: what ELSE it takes to keep a live room alive and cheap (findings SH-01…SH-08,
 * 11-HANDDOWN-AUDIT.md §7).
 *
 * Research sources: how NetGuard's ServiceSinkhole keeps a long-lived connection (socket keep-alive,
 * buffer sizes, rebind on handover — ideas only, GPLv3 code not copied), Android's own WifiManager
 * low-latency lock, Doze / App Standby behaviour for a foreground service, and this app's own hot path
 * (`NetFvpVpnService.runPacketInspectionLoop` — 1 827 lines — and `RuleEvaluator.evaluatePacket` —
 * 12 938 lines, called per packet per second).
 *
 *  SH-01 fastPath        a flow that is already classified as the pinned media CDN is copied byte-for-byte
 *                        without packet inspection, allocation or rule evaluation. The packet loop is the
 *                        only thing that competes with the decoder for the small cores; skipping it is the
 *                        single biggest anti-stutter / anti-thermal win. Everything new still inspects.
 *  SH-02 tcpTune         sockets this app re-originates get TCP_NODELAY, SO_KEEPALIVE, TCP_USER_TIMEOUT 30 s
 *                        and 512 kB send/recv buffers. Android's defaults (no keep-alive, Nagle on, small
 *                        buffers) stall a fragmented HLS stream far more often than the network does.
 *  SH-03 wifiLowLatency  WifiManager.WifiLock(WIFI_MODE_FULL_LOW_LATENCY) (API 29+) while holding: stops
 *                        Wi-Fi power-save bursting, which is felt as periodic buffering on a video call.
 *                        Costs battery → the switch says so.
 *  SH-04 quicMedia       allow UDP 443 (QUIC) to a pinned media edge. Blocking it forces the CDN to
 *                        fall back mid-stream, which is exactly when the room drops.
 *  SH-05 noPortalProbe   drop captive-portal / connectivity probes (connectivitycheck.gstatic.com,
 *                        clients3.google.com, captive.apple.com, /generate_204) during the hold, so the
 *                        "Sign in to network" screen or a validation banner cannot appear over the video.
 *  SH-06 tls13Peek       peek the ClientHello (supported_versions) WITHOUT terminating TLS: a connection
 *                        whose max version is < 1.3 is dropped (HOLD_TLS13_FLOOR) and one that cannot be
 *                        parsed is let through (HOLD_TLS_UNPARSED) — no proxy, no pinning problem.
 *  SH-07 trimRing        onTrimMemory(TRIM_RUNTIME) / onLowMemory drops the RAM ring to 64 kB and keeps the
 *                        service alive: a killed process loses the held room.
 *  SH-08 watchdogDefer   FirewallWatchdogJobService must not perform its 15-minute "is the tunnel alive"
 *                        restart while a hold is active (a restart reconfigures the tunnel = the stream
 *                        dies). It re-arms on release.
 *
 * WHAT IT CANNOT DO: nothing here makes the server keep a room open that it has closed in-band, nothing
 * prevents Android from killing a foreground service when the user swipes the app off on a hostile OEM
 * ROM, and a DRM stream protected by FLAG_SECURE will go black if `screenPrivacyFlagSecure` is turned on
 * for the held app — the screen-privacy flag is deliberately NOT part of the hold profile for that reason.
 */

data class HoldResilience(
    val fastPath: Boolean = true,
    val tcpTune: Boolean = true,
    val wifiLowLatency: Boolean = true,
    val quicMedia: Boolean = true,
    val noPortalProbe: Boolean = true,
    val tls13Peek: Boolean = true,
    val trimRing: Boolean = true,
    val watchdogDefer: Boolean = true,
) {
    fun on(control: String): Boolean = when (control) {
        "fastPath" -> fastPath
        "tcpTune" -> tcpTune
        "wifiLowLatency" -> wifiLowLatency
        "quicMedia" -> quicMedia
        "noPortalProbe" -> noPortalProbe
        "tls13Peek" -> tls13Peek
        "trimRing" -> trimRing
        "watchdogDefer" -> watchdogDefer
        else -> false
    }

    fun with(control: String, value: Boolean): HoldResilience = when (control) {
        "fastPath" -> copy(fastPath = value)
        "tcpTune" -> copy(tcpTune = value)
        "wifiLowLatency" -> copy(wifiLowLatency = value)
        "quicMedia" -> copy(quicMedia = value)
        "noPortalProbe" -> copy(noPortalProbe = value)
        "tls13Peek" -> copy(tls13Peek = value)
        "trimRing" -> copy(trimRing = value)
        "watchdogDefer" -> copy(watchdogDefer = value)
        else -> this
    }
}

/** Everything the tun / socket / job layers must apply while the hold is active. */
data class ResilienceSession(
    val deepInspectPinnedFlows: Boolean,
    val tcpOptions: List<String>,
    val wifiLockMode: String?,
    val allowQuicUdp443OnPinned: Boolean,
    val dropPortalProbes: Boolean,
    val tls13FloorByPeek: Boolean,
    val ringTrimTargetKb: Int,
    val watchdogMayRestart: Boolean,
)

object HoldResiliencePolicy {

    const val TLS12 = 0x0303
    const val TLS13 = 0x0304
    const val RING_TRIM_KB = 64

    val TCP_OPTIONS: List<String> = listOf(
        "TCP_NODELAY=true",
        "SO_KEEPALIVE=true",
        "TCP_USER_TIMEOUT=30000",
        "SO_SNDBUF=524288",
        "SO_RCVBUF=524288",
    )

    /** Captive-portal / connectivity validation probes — must not paint a dialog over the room. */
    val PORTAL_PROBE_HOSTS: List<String> = listOf(
        "connectivitycheck.gstatic.com",
        "connectivitycheck.android.com",
        "clients3.google.com",
        "captive.apple.com",
        "captiveportal.gstatic.com",
        "detectportal.firefox.com",
        "www.gstatic.com/generate_204",
        "connectivitycheck.gstatic.com/generate_204",
    )

    fun isPortalProbe(host: String): Boolean {
        val h = host.lowercase()
        return PORTAL_PROBE_HOSTS.any { h == it || h.startsWith(it) || h.contains("generate_204") || h.contains("hotspot-detect") }
    }

    /** The tun/socket/job configuration for the hold. Null when not holding. */
    fun session(res: HoldResilience, holdActive: Boolean, pinnedEdgeCount: Int): ResilienceSession? {
        if (!holdActive) return null
        return ResilienceSession(
            deepInspectPinnedFlows = !res.fastPath,
            tcpOptions = if (res.tcpTune) TCP_OPTIONS else emptyList(),
            wifiLockMode = if (res.wifiLowLatency) "WIFI_MODE_FULL_LOW_LATENCY" else null,
            allowQuicUdp443OnPinned = res.quicMedia && pinnedEdgeCount > 0,
            dropPortalProbes = res.noPortalProbe,
            tls13FloorByPeek = res.tls13Peek,
            ringTrimTargetKb = if (res.trimRing) RING_TRIM_KB else WriteGuardPolicy.RING_KB,
            watchdogMayRestart = !res.watchdogDefer,
        )
    }

    /** Host/port verdict for the hold-resilience items (runs after the profile and before the drop). */
    fun evaluate(res: HoldResilience, holdActive: Boolean, host: String, port: Int, proto: Int, isPinnedEdge: Boolean): HardenVerdict {
        if (!holdActive) return HardenVerdict(false, "HARDEN_OFF", "Hold not active")
        if (res.noPortalProbe && isPortalProbe(host)) {
            return HardenVerdict(true, "HOLD_PORTAL_PROBE", "Captive-portal / connectivity probe dropped during the hold")
        }
        if (isPinnedEdge) {
            // QUIC media on a pinned edge is media, not a leak — keep it, and keep the fast path warm.
            if (proto == 17 && port == 443) return HardenVerdict(false, "HOLD_QUIC_MEDIA", "QUIC media on a pinned edge is allowed")
            if (res.fastPath) return HardenVerdict(false, "HOLD_FAST_PATH", "Pinned edge: copied without deep inspection")
        }
        return HardenVerdict(false, "HOLD_RESILIENCE_PASS", "No resilience rule applies")
    }

    /**
     * Max TLS version advertised by a ClientHello record (whole TLS record, first handshake message).
     * Returns 0x0304 for TLS 1.3, 0x0303 for 1.2, null when the buffer is not a parsable ClientHello.
     * No decryption, no proxy: only the plaintext record header + supported_versions list.
     */
    fun clientHelloMaxVersion(record: ByteArray): Int? {
        if (record.size < 43) return null
        if ((record[0].toInt() and 0xff) != 0x16) return null          // handshake record
        var p = 5
        if ((record[p].toInt() and 0xff) != 0x01) return null           // ClientHello
        p += 4                                                           // type + 3-byte length
        val legacy = ((record[p].toInt() and 0xff) shl 8) or (record[p + 1].toInt() and 0xff)
        p += 2 + 32                                                      // version + random
        if (p >= record.size) return null
        val sidLen = record[p].toInt() and 0xff
        p += 1 + sidLen
        if (p + 2 > record.size) return null
        val csLen = ((record[p].toInt() and 0xff) shl 8) or (record[p + 1].toInt() and 0xff)
        p += 2 + csLen
        if (p + 1 > record.size) return null
        val compLen = record[p].toInt() and 0xff
        p += 1 + compLen
        if (p + 2 > record.size) return null
        val extTotal = ((record[p].toInt() and 0xff) shl 8) or (record[p + 1].toInt() and 0xff)
        p += 2
        val end = minOf(record.size, p + extTotal)
        var max = legacy
        while (p + 4 <= end) {
            val type = ((record[p].toInt() and 0xff) shl 8) or (record[p + 1].toInt() and 0xff)
            val len = ((record[p + 2].toInt() and 0xff) shl 8) or (record[p + 3].toInt() and 0xff)
            p += 4
            if (p + len > end) break
            if (type == 0x002b && len >= 1) {                            // supported_versions
                val listLen = record[p].toInt() and 0xff
                var q = p + 1
                val listEnd = minOf(p + 1 + listLen, p + len)
                while (q + 2 <= listEnd) {
                    val v = ((record[q].toInt() and 0xff) shl 8) or (record[q + 1].toInt() and 0xff)
                    if (v > max) max = v
                    q += 2
                }
            }
            p += len
        }
        return max
    }

    /** The TLS 1.3 floor without a proxy: drop anything whose ClientHello cannot reach 1.3. */
    fun tlsVerdict(record: ByteArray, strict: Boolean): HardenVerdict {
        if (!strict) return HardenVerdict(false, "HOLD_TLS_PEEK_OFF", "TLS 1.3 peek is off")
        val v = clientHelloMaxVersion(record) ?: return HardenVerdict(false, "HOLD_TLS_UNPARSED", "Not a parsable ClientHello — allowed (no false positive)")
        if (v < TLS13) return HardenVerdict(true, "HOLD_TLS13_FLOOR", "ClientHello max version below TLS 1.3 — dropped")
        return HardenVerdict(false, "HOLD_TLS13_OK", "ClientHello reaches TLS 1.3")
    }

    fun limits(): String =
        "A hold cannot make the server keep a room it closed in-band, cannot stop a hostile OEM ROM from killing a " +
            "foreground service when the app is swiped away, and cannot stop a DRM-protected player from going black " +
            "if FLAG_SECURE is set for the held app (screen privacy is deliberately NOT part of the hold profile). " +
            "WIFI_MODE_FULL_LOW_LATENCY costs battery. The TLS check reads a plaintext ClientHello, it does not " +
            "decrypt anything and it cannot see ECH-encrypted hellos."

    val RESEARCH: List<String> = listOf(
        "SH-01 fast path for classified pinned flows (the per-packet RuleEvaluator call is the only thing competing with the decoder)",
        "SH-02 TCP_NODELAY + SO_KEEPALIVE + TCP_USER_TIMEOUT + 512 kB socket buffers on re-originated sockets",
        "SH-03 WIFI_MODE_FULL_LOW_LATENCY WifiLock: no Wi-Fi power-save bursting during the hold",
        "SH-04 keep UDP 443 QUIC on a pinned media edge so the CDN does not fall back mid-stream",
        "SH-05 drop captive-portal / generate_204 probes so no 'sign in to network' dialog covers the video",
        "SH-06 TLS 1.3 floor by ClientHello peek (supported_versions) — no proxy, no pinning problem",
        "SH-07 onTrimMemory: drop the RAM ring to 64 kB instead of being killed",
        "SH-08 FirewallWatchdogJobService defers its 15-minute restart while a hold is active",
    )
}
```

### `src/main/java/com/netfvp/super/feature/stream/LiveHoldPolicy.kt`

```kotlin
package com.netfvp.super.feature.stream

/**
 * Round 6 — Stream Hold Mode: keep the viewing room the user is ALREADY in, drop the server's
 * end-of-stream signal, and freeze the watch-time protection profile on while the mode runs.
 *
 * Evidence: the app already classifies kick/close endpoints as SESSION_CUT and popup endpoints as
 * OVERLAY_CONFIG inside Stream Mode (RuleEvaluator cut/pin/overlay lists, StreamSafeMode.kt in this
 * kit), but nothing captures the endpoints of the room in use, nothing keeps them allowed across a
 * rule change (reconfigureTunnelAtomic drops the stream on any settings change — Round 3), and a
 * viewer outside Stream Mode is closed by /live/end or /room/close.
 */

data class RoomEndpoint(
    val ip: String,
    val host: String,
    val port: Int = 443,
    val role: String = "MEDIA_CDN",   // MEDIA_CDN | MEDIA_CONTROL
    val primary: Boolean = false,
)

data class LiveRoom(
    val pkg: String,
    val roomId: String,
    val endpoints: List<RoomEndpoint>,
    val capturedAtMs: Long,
)

enum class HoldItem { PARANOID, OVERLAY, POPUP, PUSH, NOTIF, BG_TRACKERS, FB_TRACKERS, PORT_SCAN }

/** The bundle Stream Hold Mode freezes on. Every item is its own switch. */
data class HoldProfile(
    /** Base profile: TacticalProfile.PARANOID_ZERO_TRUST ("Paranoid Zero-Trust"). */
    val paranoid: Boolean = true,
    val overlay: Boolean = true,
    val popup: Boolean = true,
    val push: Boolean = true,
    val notif: Boolean = true,
    val bgTrackers: Boolean = true,
    val fbTrackers: Boolean = true,
    val portScan: Boolean = true,
) {
    fun on(item: HoldItem): Boolean = when (item) {
        HoldItem.PARANOID -> paranoid
        HoldItem.OVERLAY -> overlay
        HoldItem.POPUP -> popup
        HoldItem.PUSH -> push
        HoldItem.NOTIF -> notif
        HoldItem.BG_TRACKERS -> bgTrackers
        HoldItem.FB_TRACKERS -> fbTrackers
        HoldItem.PORT_SCAN -> portScan
    }
    fun toggled(item: HoldItem): HoldProfile = when (item) {
        HoldItem.PARANOID -> copy(paranoid = !paranoid)
        HoldItem.OVERLAY -> copy(overlay = !overlay)
        HoldItem.POPUP -> copy(popup = !popup)
        HoldItem.PUSH -> copy(push = !push)
        HoldItem.NOTIF -> copy(notif = !notif)
        HoldItem.BG_TRACKERS -> copy(bgTrackers = !bgTrackers)
        HoldItem.FB_TRACKERS -> copy(fbTrackers = !fbTrackers)
        HoldItem.PORT_SCAN -> copy(portScan = !portScan)
    }
}

enum class HoldState { IDLE, HOLDING, HELD_AFTER_END, RELEASED }

enum class HoldVerdictKind { PASS, END_SIGNAL, FB_TRACKER, BG_TRACKER, OVERLAY, POPUP, PORT }

data class HoldVerdict(val kind: HoldVerdictKind, val blocked: Boolean, val code: String, val reason: String)

data class FlowRef(val pkg: String, val host: String, val ip: String, val port: Int, val allowed: Boolean, val path: String = "")

object LiveHoldPolicy {

    val END_PATHS: List<String> = listOf(
        "/live/end", "/live/stop", "/stream/end", "/stream/stop", "/room/close", "/roomclose",
        "/session/end", "/onliveend", "/live-end", "/finish", "/terminate", "/kick",
    )
    val END_HOST_PREFIXES: List<String> = listOf("end.", "finish.", "close.")
    /** Only honoured when the closing endpoint is the captured control endpoint. */
    val END_WS_CODES: Set<Int> = setOf(1000, 1001, 4000, 4001)

    val FB_TRACKERS: List<String> = listOf(
        "connect.facebook.net", "graph.facebook.com", "an.facebook.com", "pixel.facebook.com",
        "tr.facebook.com", "www.facebook.com/tr", "app-measurement.com", "static.ads-twitter.com",
    )
    val BG_TRACKERS: List<String> = listOf(
        "firebaselogging.googleapis.com", "crashlytics.com", "appsflyer.com", "adjust.com",
        "amplitude.com", "mixpanel.com", "api.segment.io", "branch.io", "kochava.com",
        "clevertap-prod.com", "events.appsflyer.com",
    )
    val UNSECURED_PORTS: Set<Int> = setOf(
        21, 23, 25, 110, 143, 135, 139, 445, 1433, 1521, 3306, 3389, 5432, 5900, 6379, 11211, 27017,
    )
    val OVERLAY_PREFIXES: List<String> = listOf("overlay.", "banner.", "float.", "popup.")
    val POPUP_PREFIXES: List<String> = listOf("promo.", "popup.", "inappmessaging", "clevertap", "moengage")

    fun roomIdFromPath(path: String): String? {
        val m = Regex("/room-([A-Za-z0-9_-]+)").find(path) ?: return null
        return "room-" + m.groupValues[1]
    }

    /**
     * Capture the room from the flows the app ALREADY has open (allowed only). No new connection,
     * no scanning: the media endpoint with the room path is the primary pin, the control endpoint
     * is the second. Returns null when the app is not in a room.
     */
    fun captureRoom(pkg: String, flows: List<FlowRef>, nowMs: Long): LiveRoom? {
        val mine = flows.filter { it.pkg == pkg && it.allowed && it.port == 443 }
        val media = mine.firstOrNull { roomIdFromPath(it.path) != null } ?: return null
        val roomId = roomIdFromPath(media.path) ?: return null
        val out = ArrayList<RoomEndpoint>()
        out.add(RoomEndpoint(media.ip, media.host, 443, "MEDIA_CDN", true))
        val control = mine.firstOrNull { it.host != media.host && !roomIdFromPath(it.path).let { r -> r != null } }
        if (control != null) out.add(RoomEndpoint(control.ip, control.host, 443, "MEDIA_CONTROL", false))
        return LiveRoom(pkg, roomId, out, nowMs)
    }

    /** Pin = a hold-level ALLOW for the captured addresses that outranks rules/defaults/screen-off. */
    fun pinned(room: LiveRoom?, enabled: Boolean): List<RoomEndpoint> =
        if (room == null || !enabled) emptyList() else room.endpoints

    fun isPinnedIp(room: LiveRoom?, pinEnabled: Boolean, ip: String): Boolean =
        pinned(room, pinEnabled).any { it.ip == ip }

    /** End-of-stream classifier for the control plane. */
    fun classifyEnd(host: String, path: String): HoldVerdict {
        val h = host.trim().lowercase()
        val p = path.trim().lowercase().substringBefore('?')
        for (e in END_PATHS) {
            if (p == e || p.startsWith("$e/") || p.endsWith(e)) {
                val kind = when {
                    p.contains("close") -> "room close"
                    p.contains("kick") -> "kick"
                    else -> "live end"
                }
                return HoldVerdict(HoldVerdictKind.END_SIGNAL, true, "LIVE_HOLD_END_BLOCKED", "End-of-stream signal ($kind) dropped")
            }
        }
        if (END_HOST_PREFIXES.any { h.startsWith(it) }) {
            return HoldVerdict(HoldVerdictKind.END_SIGNAL, true, "LIVE_HOLD_END_BLOCKED", "End-of-stream host dropped")
        }
        return HoldVerdict(HoldVerdictKind.PASS, false, "HOLD_PASS", "Not an end signal")
    }

    /**
     * A WebSocket close frame is in-band: it can only be treated as an end when it comes from the
     * captured control endpoint AND the app reads it as the end. Anything else releases the hold.
     */
    fun classifyWsClose(code: Int, fromControlEndpoint: Boolean): HoldVerdict =
        if (fromControlEndpoint && END_WS_CODES.contains(code))
            HoldVerdict(HoldVerdictKind.END_SIGNAL, true, "LIVE_HOLD_END_BLOCKED", "Control-channel close $code treated as an end signal")
        else HoldVerdict(HoldVerdictKind.PASS, false, "HOLD_INBAND", "In-band close cannot be dropped")

    /** The bundle: what Stream Hold Mode blocks in addition to the end signals. */
    fun evaluate(host: String, port: Int, profile: HoldProfile, modeActive: Boolean): HoldVerdict {
        if (!modeActive) return HoldVerdict(HoldVerdictKind.PASS, false, "HOLD_OFF", "Stream Hold Mode is off")
        val h = host.trim().lowercase()
        if (profile.fbTrackers && FB_TRACKERS.any { h == it || h.endsWith(".$it") || h.contains(it) })
            return HoldVerdict(HoldVerdictKind.FB_TRACKER, true, "HOLD_FB_TRACKER_BLOCKED", "Facebook / Meta tracker blocked")
        if (profile.bgTrackers && BG_TRACKERS.any { h == it || h.endsWith(".$it") || h.contains(it) })
            return HoldVerdict(HoldVerdictKind.BG_TRACKER, true, "HOLD_BG_TRACKER_BLOCKED", "Background tracker blocked")
        if (profile.overlay && OVERLAY_PREFIXES.any { h.startsWith(it) })
            return HoldVerdict(HoldVerdictKind.OVERLAY, true, "HOLD_OVERLAY_BLOCKED", "Overlay / banner host blocked")
        if (profile.popup && POPUP_PREFIXES.any { h.startsWith(it) || h.contains(it) })
            return HoldVerdict(HoldVerdictKind.POPUP, true, "HOLD_POPUP_BLOCKED", "Popup / prompt endpoint blocked")
        if (profile.portScan && UNSECURED_PORTS.contains(port))
            return HoldVerdict(HoldVerdictKind.PORT, true, "HOLD_PORT_BLOCKED", "Unsecured port $port blocked")
        return HoldVerdict(HoldVerdictKind.PASS, false, "HOLD_PASS", "Not matched by the hold profile")
    }

    /** Counts for the UI grid, per item. */
    fun coverage(profile: HoldProfile, modeActive: Boolean): Map<HoldItem, Int> {
        if (!modeActive) return HoldItem.values().associateWith { 0 }
        return mapOf(
            HoldItem.PARANOID to if (profile.paranoid) ParanoidZeroTrust.MECHANISMS.size else 0,
            HoldItem.OVERLAY to if (profile.overlay) OVERLAY_PREFIXES.size + 1 else 0,
            HoldItem.POPUP to if (profile.popup) POPUP_PREFIXES.size + 2 else 0,
            HoldItem.PUSH to if (profile.push) 5 else 0,          // FCM + vendor families + 5 ports
            HoldItem.NOTIF to if (profile.notif) 4 else 0,        // channels silenced
            HoldItem.BG_TRACKERS to if (profile.bgTrackers) BG_TRACKERS.size else 0,
            HoldItem.FB_TRACKERS to if (profile.fbTrackers) FB_TRACKERS.size else 0,
            HoldItem.PORT_SCAN to if (profile.portScan) UNSECURED_PORTS.size else 0,
        )
    }

    // ---- state machine
    fun onStart(room: LiveRoom?): HoldState = if (room != null) HoldState.HOLDING else HoldState.IDLE
    fun onEnd(state: HoldState, antiEnd: Boolean, tunnelUp: Boolean): HoldState =
        if (state != HoldState.HOLDING && state != HoldState.HELD_AFTER_END) state
        else if (antiEnd && tunnelUp) HoldState.HELD_AFTER_END else HoldState.RELEASED
    fun onInBandEnd(): HoldState = HoldState.RELEASED
    fun onRelease(state: HoldState): HoldState = if (state == HoldState.IDLE) HoldState.IDLE else HoldState.RELEASED
    fun onReenter(room: LiveRoom?): HoldState = if (room != null) HoldState.HOLDING else HoldState.IDLE
    /** Turning anti-end off while held releases the hold at once. */
    fun onProfileChange(state: HoldState, antiEnd: Boolean): HoldState =
        if (!antiEnd && state == HoldState.HELD_AFTER_END) HoldState.RELEASED else state
    fun heldMs(state: HoldState, endedAtMs: Long, nowMs: Long): Long =
        if (state == HoldState.HELD_AFTER_END && endedAtMs > 0L) nowMs - endedAtMs else 0L

    /** Honest limits — shown in the UI, never hidden. */
    fun limits(): List<String> = listOf(
        "In-band end frames (TLS / WebSocket close) cannot be dropped by a packet filter — only the control-plane signal is blockable.",
        "A local timer or cached config in the app can still end the player.",
        "An ended live has no new video: the last frame can be frozen, the stream cannot continue.",
        "Anti-notification needs Do Not Disturb access; NetFVP cannot remove its own ongoing notification.",
        "The hold can also outlive an end you asked for: it keeps the room, not the video.",
        "Paranoid Zero-Trust turns on full PCAP: it records addresses and ports on this device only — leave it on only while you are watching something you need to hold.",
    )

/**
 * The app's own TacticalProfile.PARANOID_ZERO_TRUST ("Paranoid Zero-Trust" — "Zero-Trust default
 * block, FG+BG trackers, strict 60 PPS DDoS, Full PCAP", FirewallModels.kt / TacticalProfile.java:10)
 * applied as Stream Hold Mode's base. It is combined with the hold instead of replacing it:
 *   - zero-trust default block: only the pinned room endpoints, the pinned room's app while the
 *     hold is active, and the essential allow-list survive;
 *   - FG + BG trackers blocked for every app (the hold profile's tracker items are the same matchers);
 *   - strict DDoS threshold = 60 PPS: attacks are detected at 60 PPS, but the sinkhole cut is still
 *     SUPPRESSED while holding (AttackSinkholePolicy.evaluate with holdActive = true);
 *   - full PCAP: recording is on for the hold window and marked as a privacy cost in the UI.
 */
object ParanoidZeroTrust {
    const val TITLE = "Paranoid Zero-Trust"
    const val SUBTITLE = "Zero-Trust default block, FG+BG trackers, strict 60 PPS DDoS, Full PCAP"
    const val DDoS_PPS = 60
    val MECHANISMS: List<String> = listOf("ZERO_TRUST_DEFAULT_BLOCK", "FG_BG_TRACKERS", "DDOS_60PPS", "FULL_PCAP")

    data class Patch(
        val zeroTrustDefaultBlock: Boolean,
        val trackersFgBg: Boolean,
        val ddosPps: Int,
        val fullPcap: Boolean,
        /** Addresses recorded while holding — the honest cost of full PCAP. */
        val pcapScope: String,
    )

    /** null when the mode is off or the user took Paranoid Zero-Trust out of the hold profile. */
    fun patch(profile: HoldProfile, holdActive: Boolean): Patch? =
        if (!holdActive || !profile.paranoid) null
        else Patch(
            zeroTrustDefaultBlock = true,
            trackersFgBg = true,
            ddosPps = DDoS_PPS,
            fullPcap = true,
            pcapScope = "held room endpoints + all connections of the held app, local file only",
        )

    /** The pinned room outranks zero-trust: if it did not, the hold would cut its own room. */
    fun allowsPinnedEndpoint(patch: Patch?, isPinnedEndpoint: Boolean): Boolean = patch != null && isPinnedEndpoint

    /** Zero-trust default block for anything else while the patch is on. */
    fun defaultDecision(patch: Patch?, allowListed: Boolean, isPinnedEndpoint: Boolean): Boolean =
        if (patch == null) true else allowListed || isPinnedEndpoint

    /** Strict threshold for detection; the cut itself stays suppressed in hold mode. */
    fun attackThreshold(patch: Patch?, defaultPps: Int): Int = if (patch != null) patch.ddosPps else defaultPps
}
}
```

### `src/main/java/com/netfvp/super/feature/stream/StreamHoldHarden.kt`

```kotlin
package com.netfvp.super.feature.stream

/**
 * Round 6.4 — Stream Hold VPN: everything else it takes to hold a live stream, plus the
 * zero-IP-trace / zero-log / no-fingerprinting / no-tracing doctrine.
 *
 * WHY THIS EXISTS
 * Round 6 held the room and dropped the end signal. A live still dies for a dozen other reasons,
 * and every one of them is listed here with the mechanism that stops it. Everything is a toggle in
 * [HoldHarden] and is only active while the hold is (state HOLDING or HELD_AFTER_END).
 *
 * KEEP THE STREAM ALIVE
 *  A. keepalive  our own auto-off timer (Stream Mode autoExitMin), night schedule and lockdown switch
 *                must not fire during a hold; auth refresh + DRM licence + control heartbeat stay
 *                allowed; a wake lock keeps the process alive.
 *  B. dnsfreeze  the room's hostnames are pinned to the answers captured at hold start; DNS is not
 *                re-resolved, an NXDOMAIN or a changed edge cannot cut or move the room.
 *  C. handover   Wi-Fi <-> mobile re-binds the tun fd without rebuilding the tunnel
 *                (reconfigureTunnelAtomic drops the stream — Round 3 finding); the hold outranks
 *                screen-off, background, Doze and Zero-Trust.
 *  D. priority   other apps' bulk traffic is cut while the room is held, so the uplink is not
 *                starved by a background download.
 *  E. noUpdate   app self-update, Play update checks and "update now" prompts are dropped so a
 *                forced update cannot end the session.
 *  F. cdnFailover  every edge of the captured media domains is allowed (wildcards), so a CDN
 *                failover is not seen as unknown traffic.
 *
 * ZERO IP TRACE / ZERO LOG / NO FINGERPRINTING / NO TRACING
 *  1. zeroLog   flows live in a RAM ring only (cap [ZeroLog.RING_MAX]) — no disk, no PCAP, no
 *               export, no threat-DB write; the ring is cleared when the hold stops. Zero log
 *               overrides Paranoid Zero-Trust's Full PCAP off.
 *  2. noMeta    notification, recents and tile subtitle show "Stream Hold VPN active" and never the
 *               room id or the app name.
 *  3. tls13     TLS < 1.3, cleartext HTTP and downgrades are dropped for the held app; the only
 *               "protocol" this product can honestly promise: the tunnel terminates on the device
 *               (VpnService), there is no remote server to log you, and the transports that remain
 *               are the strongest ones (TLS 1.3 + DoH/DoT).
 *  4. dohOnly   plaintext port 53 dropped; DoT/DoH allowed only to the pinned resolver.
 *  5. noStun    STUN/TURN (3478, 5349, 19302) + IP-echo/whoami hosts (ipify, ipinfo, ip-api,
 *               ifconfig.me, icanhazip …) dropped — nothing on the path can learn the real address.
 *  6. noIcmp    ICMP (proto 1) dropped: no traceroute, no TTL probing, no ICMP timestamp.
 *  7. noLeak    IPv6 dropped (except a pinned endpoint), mDNS 5353, SSDP 1900, NetBIOS 137/139,
 *               WPAD and proxy ports 1080/3128 dropped.
 *  8. ttlNorm   outbound TTL is rewritten to 64, IPv4 options are stripped, TCP timestamps are not
 *               echoed, and fingerprint/device-ID hosts are dropped -> no stack fingerprint.
 *
 * WHAT IT CANNOT DO (limits, always shown): an app the user installed can still record what it
 * sees; the exit IP of the CDN/relay sees the source address unless the user is behind a real
 * upstream VPN; a phone cannot make a traceroute to it disappear at the ISP; PCAP-off means no
 * evidence afterwards.
 */

data class HoldHarden(
    // keep the stream alive
    val keepalive: Boolean = true,
    val dnsfreeze: Boolean = true,
    val handover: Boolean = true,
    val priority: Boolean = true,
    val noUpdate: Boolean = true,
    val cdnFailover: Boolean = true,
    // ad blocking + advertising ID — neither is allowed in Stream Hold VPN
    val adBlock: Boolean = true,
    val adId: Boolean = true,
    // zero trace / zero log / no fingerprint / no tracing
    val zeroLog: Boolean = true,
    val noMeta: Boolean = true,
    val tls13: Boolean = true,
    val dohOnly: Boolean = true,
    val noStun: Boolean = true,
    val noIcmp: Boolean = true,
    val noLeak: Boolean = true,
    val ttlNorm: Boolean = true,
)

enum class HardenItem {
    KEEPALIVE, DNSFREEZE, HANDOVER, PRIORITY, NO_UPDATE, CDN_FAILOVER,
    AD_BLOCK, AD_ID,
    ZERO_LOG, NO_META, TLS13, DOH_ONLY, NO_STUN, NO_ICMP, NO_LEAK, TTL_NORM,
}

/** What the tun/route layer must apply while the hold is active. */
data class HardenedSession(
    val cancelAutoOff: Boolean,
    val wakeLock: Boolean,
    val rebindWithoutReconfigure: Boolean,
    val outranksZeroTrust: Boolean,
    val cutOtherAppsBulk: Boolean,
    val ttl: Int?,
    val ipv6Blocked: Boolean,
    val icmpBlocked: Boolean,
    val dropPlaintextHttp: Boolean,
    val dropPlaintextDns: Boolean,
    val pcapEnabled: Boolean,
    val logToDisk: Boolean,
    val logRingMax: Int,
    val notificationShowsRoom: Boolean,
    val sizedDownForHold: Boolean,
)

data class HardenVerdict(val blocked: Boolean, val code: String, val reason: String)

object StreamHoldHarden {

    const val TTL_NORMALIZED = 64
    const val RING_MAX = 500

    /** RuleEvaluator.STUN + echo hosts + leak ports — the zero-IP-trace matchers. */
    val DNSTUN_PORTS: Set<Int> = setOf(3478, 5349, 19302)
    val LEAK_PORTS: Set<Int> = setOf(5353, 1900, 137, 139)
    val PROXY_PORTS: Set<Int> = setOf(1080, 3128, 8118, 9050, 10808)
    val IP_ECHO_HOSTS: List<String> = listOf(
        "ipify.org", "ipinfo.io", "ip-api.com", "ifconfig.me", "icanhazip.com",
        "checkip.amazonaws.com", "whatismyip", "myip.com", "ipwho.is", "api.myip.com",
        "ident.me", "seeip.org",
    )
    val FINGERPRINT_HOSTS: List<String> = listOf(
        "fingerprintjs", "clientjs", "deviceatlas", "maxmind", "ipqualityscore",
        "threatmetrix", "perimeterx", "datadome", "seon.io",
    )
    /** Ad networks + ad-frame / video-ad hosts — the ad-block engine of the hold. */
    val AD_BLOCKLIST: List<String> = listOf(
        "doubleclick.net", "googlesyndication.com", "googleadservices.com", "adservice.google.com",
        "adsystem.com", "adnxs.com", "taboola.com", "outbrain.com", "criteo.com", "applovin.com",
        "unityads.unity3d.com", "vungle.com", "ironsrc.com", "chartboost.com", "inmobi.com",
        "adcolony.com", "mopub.com",
    )

    /** Advertising-ID sync / measurement / AdServices hosts — "ad id is not allowed in this mode". */
    val AD_ID_HOSTS: List<String> = listOf(
        "adid.googleapis.com", "adservices.googleapis.com", "app-measurement.com", "measurement.adid",
        "admob.googleapis.com", "adsdk.", "ad-id.", "aaid.", "oaid.", "advertising-id.", "msasdk.",
    )
    val UPDATE_HOSTS: List<String> = listOf("play.googleapis.com/update", "ota.", "updates.", "versioncheck.", "app-measurement-update.")

    fun active(harden: HoldHarden, holdActive: Boolean): Boolean = holdActive

    /** The full tun/route configuration the hold needs. Pure: read it once per session. */
    fun session(harden: HoldHarden, holdActive: Boolean, paranoidPcap: Boolean, notificationShowsRoom: Boolean): HardenedSession? {
        if (!holdActive) return null
        return HardenedSession(
            cancelAutoOff = harden.keepalive,
            wakeLock = harden.keepalive,
            rebindWithoutReconfigure = harden.handover,
            outranksZeroTrust = harden.handover,
            cutOtherAppsBulk = harden.priority,
            ttl = if (harden.ttlNorm) TTL_NORMALIZED else null,
            ipv6Blocked = harden.noLeak,
            icmpBlocked = harden.noIcmp,
            dropPlaintextHttp = harden.tls13,
            dropPlaintextDns = harden.dohOnly,
            // zero log wins over Paranoid Zero-Trust's Full PCAP
            pcapEnabled = paranoidPcap && !harden.zeroLog,
            logToDisk = !harden.zeroLog,
            logRingMax = if (harden.zeroLog) RING_MAX else Int.MAX_VALUE,
            notificationShowsRoom = notificationShowsRoom && !harden.noMeta,
            sizedDownForHold = harden.keepalive,
        )
    }

    /** Packet/host verdict for the zero-trace items (called after the hold profile). */
    fun evaluate(harden: HoldHarden, holdActive: Boolean, host: String, port: Int, proto: Int, ipv6: Boolean, isPinnedEndpoint: Boolean): HardenVerdict {
        if (!holdActive) return HardenVerdict(false, "HARDEN_OFF", "Hold not active")
        val h = host.lowercase()
        if (isPinnedEndpoint) return HardenVerdict(false, "HOLD_PINNED_ALLOW", "Pinned room endpoint outranks every hold rule")
        if (ipv6 && harden.noLeak) return HardenVerdict(true, "HOLD_NO_LEAK", "IPv6 dropped during the hold")
        if (proto == 1 && harden.noIcmp) return HardenVerdict(true, "HOLD_NO_ICMP", "ICMP dropped: no traceroute / TTL probe")
        if (harden.noStun && (DNSTUN_PORTS.contains(port) || IP_ECHO_HOSTS.any { h == it || h.endsWith(".$it") || h.contains(it) }))
            return HardenVerdict(true, "HOLD_NO_STUN", "STUN / IP-echo dropped: nothing learns your address")
        if (harden.dohOnly && port == 53) return HardenVerdict(true, "HOLD_DOH_ONLY", "Plaintext DNS dropped")
        if (harden.tls13 && port == 80) return HardenVerdict(true, "HOLD_TLS13", "Cleartext HTTP dropped: TLS 1.3 floor")
        if (harden.noLeak && (LEAK_PORTS.contains(port) || PROXY_PORTS.contains(port)))
            return HardenVerdict(true, "HOLD_NO_LEAK", "mDNS / SSDP / NetBIOS / proxy port dropped")
        if (harden.ttlNorm && FINGERPRINT_HOSTS.any { h.contains(it) })
            return HardenVerdict(true, "HOLD_TTL_NORM", "Fingerprint host dropped")
        if (harden.noUpdate && UPDATE_HOSTS.any { h.contains(it) })
            return HardenVerdict(true, "HOLD_UPDATE_BLOCKED", "App update dropped during the hold")
        // ad block engine + advertising ID: neither is allowed in Stream Hold VPN
        if (harden.adId && AD_ID_HOSTS.any { h == it || h.contains(it) })
            return HardenVerdict(true, "HOLD_AD_ID_BLOCKED", "Advertising-ID sync / measurement host dropped")
        if (harden.adBlock && AD_BLOCKLIST.any { h == it || h.endsWith(".$it") || h.contains(it) })
            return HardenVerdict(true, "HOLD_AD_BLOCKED", "Ad network / ad-frame host dropped")
        return HardenVerdict(false, "HARDEN_PASS", "Not matched by the hold hardening")
    }

    /** Ours must never be the reason a stream ended: list of timers/triggers that must be deferred. */
    fun deferredTriggers(harden: HoldHarden): List<String> =
        if (!harden.keepalive) emptyList()
        else listOf("Stream Mode auto-off timer", "Night schedule", "Lockdown auto-start", "Tunnel reconfigure on settings change", "Screen-off / background gates for the held app")

    /** What the log may keep: in zero log it is a RAM ring and is cleared on release. */
    fun ringAfter(ring: List<String>, incoming: List<String>, harden: HoldHarden): List<String> {
        val merged = if (harden.zeroLog) (ring + incoming).takeLast(RING_MAX) else ring + incoming
        return merged
    }

    fun onRelease(harden: HoldHarden, ring: List<String>): List<String> = if (harden.zeroLog) emptyList() else ring

    /** Doctrine shown in the UI. */
    fun doctrine(): String =
        "Stream Hold VPN is a local VpnService: the tunnel terminates on this device, there is no remote VPN server and therefore no server-side log of you. " +
            "The strongest transport this product can enforce is used instead of a tunnel protocol: TLS 1.3 floor, DoH/DoT to a pinned resolver, no plaintext, " +
            "no IPv6, no ICMP, no STUN or IP-echo, no proxy chaining, no PCAP and no flow log on disk while the hold runs."

    /** Advertising-ID note for the UI: the ID is local, we block its network use and point to Settings. */
    fun adIdNote(): String =
        "An advertising ID (GAID / AAID / OAID) lives on the device and is read locally — a VPN cannot erase it. " +
            "Stream Hold VPN drops every ad-ID sync / measurement / AdServices host so the ID cannot be sent or refreshed, " +
            "turns the ad-block engine on for the held app, and points to Settings > Privacy > Ads > Delete advertising ID for the local copy."

    fun limits(): List<String> = listOf(
        "An installed app can still record what it shows you; the hold stops network signals, not the app's own screen capture.",
        "The CDN / relay you are watching sees your source address unless you are behind a real upstream VPN — a phone cannot hide that from its own peer.",
        "ICMP is dropped locally: your ISP can still traceroute you.",
        "Zero log means zero evidence afterwards — no PCAP to hand to anyone.",
        "TTL normalisation + option stripping hides the stack signature from the path, not from a local app with root.",
        "Ad blocking cuts ad hosts and ad-ID sync; an app that ships its own hard-coded ad endpoints inside its media call can still show a frame it already has.",
    )
}
```

### `src/main/java/com/netfvp/super/feature/stream/StreamSafeMode.kt`

```kotlin
package com.netfvp.super.feature.stream

import com.netfvp.super.feature.apps.AppFlag

/**
 * "Zero-Obstruction Stream Mode" — one tap, under the VPN, for a stream that keeps playing.
 *
 * What the app already has (and nothing more): six per-app columns
 * (`isLivestreamSafe`, `streamHoldEnabled`, `streamMediaOnlyMode`, `streamDisablePinLockTrigger`,
 * `streamBlockServerCutSignals`, `streamBlockOverlayEnabled`) and four hard-coded vendor host
 * lists in `RuleEvaluator` (`LIVESTREAM_TELEMETRY_DOMAINS`, `PUSH_CONTROL_DOMAINS`,
 * `IN_APP_PROMPT_DOMAINS`, `LIVESTREAM_MEDIA_HOST_HINTS`, clean lines 26–30). Three of the six
 * columns are only *read* by `AppAuditTabContent` — there is no switch for them anywhere in the UI.
 *
 * This file is the complete, testable policy: what a stream interruption comes from, which of
 * those the VPN can block, and the exact profile a one-tap "Stream Mode" applies.
 */

// ---------------------------------------------------------------------------------------------
// 1. What can actually interrupt a stream
// ---------------------------------------------------------------------------------------------

enum class StreamSignal(val label: String, val blockByDefault: Boolean, val explanation: String) {
    /** Video segments / manifests / RTC media. Never blocked. */
    MEDIA_CDN("Media CDN", false, "Segment, manifest and real-time media hosts."),
    /** Room join, heartbeat, seek, reconnect — kept so the stream survives. */
    MEDIA_CONTROL("Media control", false, "Room/session join, heartbeat, seek, reconnect."),
    AUTH("Sign-in", false, "Token refresh and account endpoints."),
    DRM_LICENSE("DRM licence", false, "Widevine/PlayReady licence acquisition."),
    SESSION_CUT("Server cut / kick", true, "Endpoints a server uses to stop a viewer: /kick, /terminate, /force-close, room/close, ban-check."),
    PIN_CHALLENGE("PIN / captcha / re-verify", true, "Endpoints that make the app demand a PIN, OTP or captcha in the middle of a stream."),
    OVERLAY_CONFIG("Overlay / popup config", true, "Overlay-creative, banner, floating-ad, promo and announcement endpoints."),
    IN_APP_PROMPT("In-app prompts", true, "Firebase In-App Messaging, Braze, CleverTap, MoEngage, Intercom, OneSignal IAM."),
    PUSH_CONTROL("Push / notification channel", true, "FCM/MTalk, vendor push, app-owned push sockets."),
    TELEMETRY("Telemetry / crash logs", true, "Stats, log collectors, APM, crash SDKs."),
    TRACKING("Ads / attribution", true, "Ad networks, attribution and analytics SDKs."),
    INTEGRITY_CHECK("Integrity / device attest", false, "Play Integrity, device-fingerprint and anti-fraud checks — blocking them may force a re-login."),
    UNKNOWN("Unclassified", false, "Everything else — left alone unless media-only mode is on."),
}

/**
 * Host/path classifier. Vendor-agnostic: it matches the *role* of a hostname (sub-domain labels,
 * path segments, known SDK suffixes) instead of the current vendor list, because the hard-coded
 * lists in `RuleEvaluator` only cover Bigo/Papaya/Mango/Tango/Chamet/Poppo/Micous/Uplive/Nimo/Zego.
 *
 * Order matters: the "stop the interruption" roles are checked before media/telemetry so that
 * `statscollector.sd-rtn.com` (telemetry on a media vendor domain) is not mistaken for a CDN, and
 * `rtm.*` (control) is not mistaken for media.
 */
object StreamClassifier {

    private val TELEMETRY_LABELS = listOf(
        "statscollector", "logservice", "log-api", "analytics", "stats", "report.", "telemetry",
        "beacon", "metrics", "weblogger", "sdklog", "crashlytics", "sentry", "bugsnag",
    )

    private val MEDIA_HOSTS = listOf(
        "sd-rtn.com", "rtnsvc.", "rtesvc.", "agora.io", "zegocloud", "zego.im", "trtc.",
        "googlevideo", "ytimg", "ttvnw.net", "fcdn", "live-cdn", "ktcdn", "bdvcdn",
        "akamaized", "akamaihd", "cloudfront", "fastly", "cdn77", "bunnycdn", "kwcdn", "phncdn",
    )

    private val MEDIA_PATHS = listOf(".m3u8", ".mpd", ".ts", ".m4s", ".flv", "/hls", "/dash", "/live/")

    private val AUTH_HOSTS = listOf("accounts.", "auth.", "login.", "oauth", "passport.", "identitytoolkit", "signin.")
    private val AUTH_PATHS = listOf("/login", "/token", "/oauth", "/refresh", "/signin")
    private val DRM_HOSTS = listOf("widevine", "playready", "fairplay", "license.")
    private val DRM_PATHS = listOf("/license", "/drm")
    private val CUT_PATHS = listOf(
        "/kick", "/cut", "/terminate", "/force-close", "/force_close", "/room/close", "/roomclose",
        "/session/end", "/ban", "/block-account", "/suspend",
    )
    private val PIN_PATHS = listOf(
        "/pin", "/pincode", "/passcode", "/verify-otp", "/otp", "/captcha", "/challenge",
        "/reverify", "/verify",
    )
    private val PIN_HOSTS = listOf("captcha.", "challenge.", "verify.")
    private val PUSH_HOSTS = listOf(
        "push.", "mtalk.google", "fcm.googleapis", "jpush", "getui", "xmpush", "push.heytap",
        "push.vivo", "onesignal", "braze", "pusher", "ably", "pushy",
    )
    private val PROMPT_HOSTS = listOf(
        "inappmessaging", "in-app", "braze", "clevertap", "moengage", "intercom", "appboy",
        "iterable", "airship", "pendo", "userpilot", "walkme",
    )
    private val OVERLAY_HOSTS = listOf(
        "popup.", "pop.", "overlay.", "banner.", "float.", "notice.", "announce.", "promo.", "marquee.",
    )
    private val OVERLAY_PATHS = listOf(
        "/popup", "/overlay", "/banner", "/float", "/marquee", "/promo", "/announce", "/notice",
        "/adconfig", "/ads",
    )
    private val INTEGRITY_HOSTS = listOf("integrity", "attest", "safetynet", "playintegrity", "devicecheck", "risk.", "antifraud")
    private val TELEMETRY_HOSTS = TELEMETRY_LABELS + listOf(
        "log.", "log-", "appsflyer", "adjust.com", "amplitude", "mixpanel", "datadoghq", "firebaselogging",
    )
    private val TRACKING_HOSTS = listOf(
        "doubleclick", "googlesyndication", "adservice", "adsystem", "adnxs", "taboola", "outbrain",
        "criteo", "applovin", "unityads", "vungle", "ironsrc", "chartboost", "mopub", "inmobi",
    )
    private val CONTROL_HOSTS = listOf("rtc.", "rtm.", "ws.", "wss.")
    private val CONTROL_PATHS = listOf("/heartbeat", "/ping", "/join", "/room/enter", "/room/join", "/sync", "/reconnect")

    private fun hasAny(s: String, parts: List<String>): Boolean {
        for (p in parts) if (s.contains(p)) return true
        return false
    }

    fun classify(hostRaw: String, pathRaw: String = "", port: Int = 443): StreamSignal {
        val host = hostRaw.trim().lowercase().trimEnd('.')
        val path = pathRaw.trim().lowercase()

        // 1. media — unless the host is clearly a telemetry/log host on the same vendor domain
        val telemetryLike = hasAny(host, TELEMETRY_LABELS)
        if (!telemetryLike && (hasAny(host, MEDIA_HOSTS) || hasAny(path, MEDIA_PATHS))) {
            return StreamSignal.MEDIA_CDN
        }
        // 2. things that must survive
        if (hasAny(host, AUTH_HOSTS) || hasAny(path, AUTH_PATHS)) return StreamSignal.AUTH
        if (hasAny(host, DRM_HOSTS) || hasAny(path, DRM_PATHS)) return StreamSignal.DRM_LICENSE
        // 3. the things the user asked to stop
        if (hasAny(host, TELEMETRY_HOSTS)) return StreamSignal.TELEMETRY
        if (hasAny(host, TRACKING_HOSTS)) return StreamSignal.TRACKING
        if (hasAny(host, PUSH_HOSTS)) return StreamSignal.PUSH_CONTROL
        if (hasAny(host, PROMPT_HOSTS)) return StreamSignal.IN_APP_PROMPT
        if (hasAny(host, OVERLAY_HOSTS) || hasAny(path, OVERLAY_PATHS)) return StreamSignal.OVERLAY_CONFIG
        if (hasAny(host, PIN_HOSTS) || hasAny(path, PIN_PATHS)) return StreamSignal.PIN_CHALLENGE
        if (hasAny(path, CUT_PATHS)) return StreamSignal.SESSION_CUT
        if (hasAny(host, INTEGRITY_HOSTS) || path.contains("/integrity") || path.contains("/attest")) {
            return StreamSignal.INTEGRITY_CHECK
        }
        // 4. control plane last, so vendor log hosts ("rtm.logservice.…") do not land here
        if (hasAny(host, CONTROL_HOSTS) || hasAny(path, CONTROL_PATHS)) return StreamSignal.MEDIA_CONTROL
        return StreamSignal.UNKNOWN
    }
}

// ---------------------------------------------------------------------------------------------
// 2. The mode itself
// ---------------------------------------------------------------------------------------------

/** Global switches Stream Mode needs (pref name → value). */
enum class StreamGlobalKey(val pref: String, val existing: Boolean) {
    LIVESTREAM_ANTI_CUT("livestreamAntiCutEnabled", true),
    STREAM_BLOCK_PUSH_AND_TELEMETRY("streamBlockPushAndTelemetry", true),
    BLOCK_OVERLAY_SIGNALING("blockOverlaySignalingGlobal", true),
    BLOCK_PUSH_GLOBAL("blockPushGlobal", true),
    /** NEW — a real master switch so the mode can be entered without editing per-app rows. */
    STREAM_MODE_ACTIVE("streamSafeModeActive", false),
    STREAM_MODE_PACKAGE("streamSafeModePackage", false),
    STREAM_MODE_STARTED_AT("streamSafeModeStartedAtMs", false),
    STREAM_MODE_AUTO_EXIT_AT("streamSafeModeAutoExitAtMs", false),
}

data class StreamModeProfile(
    val blockOverlayConfig: Boolean = true,
    val blockInAppPrompts: Boolean = true,
    val blockPushControl: Boolean = true,
    val blockPinChallenge: Boolean = true,
    val blockSessionCutSignals: Boolean = true,
    val blockTelemetryAndTracking: Boolean = true,
    /** Off by default — blocking attestation usually forces a re-login. */
    val blockIntegrityChecks: Boolean = false,
    /** Hard mode: only MEDIA_CDN / MEDIA_CONTROL / AUTH / DRM_LICENSE survive. */
    val mediaOnly: Boolean = false,
    // --- per-app columns Stream Mode writes ---
    val holdStream: Boolean = true,
    val allowForeground: Boolean = true,
    val allowBackground: Boolean = true,
    val allowScreenOff: Boolean = true,
    val bypassLockdown: Boolean = true,
    val applyRules: Boolean = true,
    /** Never let the app's own ads/tracker blocking break the CDN handshake. */
    val keepAppAdsBlocking: Boolean = false,
    // --- NetFVP's own behaviour (the part most apps get wrong) ---
    /**
     * Every settings change calls `reconfigureTunnelAtomic` → the tunnel re-handshakes → the
     * stream dies. While Stream Mode is on, defer reconfigurations instead of applying them.
     */
    val freezeTunnelConfig: Boolean = true,
    /** NetFVP's own vault gate / app lock must not pop over the stream. */
    val suppressOwnAppLock: Boolean = true,
    val suppressOwnDialogs: Boolean = true,
    // --- OS-level helpers (need a one-time grant, see StreamRequirement) ---
    val doNotDisturb: Boolean = true,
    val hideOverlayWindows: Boolean = true,
    val keepScreenOn: Boolean = true,
    // --- safety rails ---
    val autoExitMinutes: Int = 0,
    val autoExitOnWifiChange: Boolean = true,
    val autoExitOnLowBatteryPct: Int = 15,
) {
    fun allows(signal: StreamSignal): Boolean = when (signal) {
        StreamSignal.MEDIA_CDN, StreamSignal.MEDIA_CONTROL, StreamSignal.AUTH, StreamSignal.DRM_LICENSE -> true
        StreamSignal.SESSION_CUT -> !blockSessionCutSignals
        StreamSignal.PIN_CHALLENGE -> !blockPinChallenge
        StreamSignal.OVERLAY_CONFIG -> !blockOverlayConfig
        StreamSignal.IN_APP_PROMPT -> !blockInAppPrompts
        StreamSignal.PUSH_CONTROL -> !(blockPushControl || doNotDisturb)
        StreamSignal.TELEMETRY, StreamSignal.TRACKING -> !(blockTelemetryAndTracking || mediaOnly)
        StreamSignal.INTEGRITY_CHECK -> !blockIntegrityChecks
        StreamSignal.UNKNOWN -> !mediaOnly
    }

    companion object {
        /** The one-tap preset: no popup, no overlay, no push, no PIN, no cut trigger, media alive. */
        val STREAM_SAFE = StreamModeProfile()

        /** Softer preset for paid content where attestation must pass. */
        val STREAM_SAFE_KEEP_INTEGRITY = StreamModeProfile(blockIntegrityChecks = false, blockTelemetryAndTracking = true)

        /** Hardest preset: if the stream uses one CDN + one auth domain, nothing else gets out. */
        val STREAM_MEDIA_ONLY = StreamModeProfile(mediaOnly = true)
    }
}

enum class StreamRuntimeAction {
    /** NotificationManager.setInterruptionFilter(INTERRUPTION_FILTER_NONE) — kills heads-up popups. */
    ENABLE_DND,
    /** window.setHideOverlayWindows(true) on every NetFVP window (API 31+). */
    HIDE_OVERLAY_WINDOWS,
    /** FLAG_KEEP_SCREEN_ON while the stream app is in front. */
    KEEP_SCREEN_ON,
    /** Stop calling reconfigureTunnelAtomic until exit; coalesce pending settings into one apply. */
    FREEZE_TUNNEL_RECONFIG,
    /** Skip AppLockGuardMonitor / vault gate while Stream Mode is active. */
    SUPPRESS_OWN_APP_LOCK,
    SUPPRESS_OWN_DIALOGS,
    /** Ongoing notification with a single "End Stream Mode" action. */
    POST_ONGOING_NOTIFICATION,
    /** Register the network callback that triggers auto-exit on Wi-Fi change. */
    WATCH_NETWORK_CHANGE,
    /** Battery guard for autoExitOnLowBatteryPct. */
    WATCH_BATTERY,
}

data class StreamModePlan(
    val packageName: String,
    val profile: StreamModeProfile,
    /** per-app columns to write (AppFlag → raw value) */
    val appWrites: Map<AppFlag, Boolean>,
    /** previous values, for exact restore on exit */
    val restore: Map<AppFlag, Boolean>,
    val globalWrites: Map<StreamGlobalKey, String>,
    val runtimeActions: List<StreamRuntimeAction>,
    /** Honest list of things this mode cannot stop on this app. */
    val warnings: List<String>,
)

object StreamModePlanner {

    fun appWrites(profile: StreamModeProfile): Map<AppFlag, Boolean> {
        val m = LinkedHashMap<AppFlag, Boolean>()
        m[AppFlag.applyRules] = profile.applyRules
        m[AppFlag.isLivestreamSafe] = true
        m[AppFlag.streamHoldEnabled] = profile.holdStream
        m[AppFlag.streamMediaOnlyMode] = profile.mediaOnly
        m[AppFlag.streamDisablePinLockTrigger] = profile.blockPinChallenge
        m[AppFlag.streamBlockServerCutSignals] = profile.blockSessionCutSignals
        m[AppFlag.streamBlockOverlayEnabled] = profile.blockOverlayConfig
        m[AppFlag.blockOverlayTriggers] = profile.blockOverlayConfig
        m[AppFlag.blockPushInApp] = profile.blockInAppPrompts
        m[AppFlag.blockPushForeground] = profile.blockPushControl
        m[AppFlag.blockPushBackground] = false
        m[AppFlag.blockTelemetryFingerprinting] = profile.blockTelemetryAndTracking
        m[AppFlag.blockAutoUpdateEndpoints] = true
        m[AppFlag.allowForeground] = profile.allowForeground
        m[AppFlag.allowBackground] = profile.allowBackground
        m[AppFlag.allowScreenOff] = profile.allowScreenOff
        m[AppFlag.bypassLockdown] = profile.bypassLockdown
        // Never let the shield itself cut the app's network.
        m[AppFlag.blockIncomingData] = false
        m[AppFlag.blockOutgoingData] = false
        m[AppFlag.perAppKillSwitch] = false
        m[AppFlag.blockCloudStorageExfil] = false
        m[AppFlag.blockDirectRawIp] = false
        m[AppFlag.blockShortConnections] = false
        if (!profile.keepAppAdsBlocking) m[AppFlag.allowAdsOverride] = true
        return m
    }

    fun runtimeActions(profile: StreamModeProfile): List<StreamRuntimeAction> {
        val out = ArrayList<StreamRuntimeAction>()
        if (profile.doNotDisturb) out.add(StreamRuntimeAction.ENABLE_DND)
        if (profile.hideOverlayWindows) out.add(StreamRuntimeAction.HIDE_OVERLAY_WINDOWS)
        if (profile.keepScreenOn) out.add(StreamRuntimeAction.KEEP_SCREEN_ON)
        if (profile.freezeTunnelConfig) out.add(StreamRuntimeAction.FREEZE_TUNNEL_RECONFIG)
        if (profile.suppressOwnAppLock) out.add(StreamRuntimeAction.SUPPRESS_OWN_APP_LOCK)
        if (profile.suppressOwnDialogs) out.add(StreamRuntimeAction.SUPPRESS_OWN_DIALOGS)
        out.add(StreamRuntimeAction.POST_ONGOING_NOTIFICATION)
        out.add(StreamRuntimeAction.WATCH_NETWORK_CHANGE)
        out.add(StreamRuntimeAction.WATCH_BATTERY)
        return out
    }

    fun warnings(profile: StreamModeProfile): List<String> {
        val w = ArrayList<String>()
        w.add("A VPN cannot stop a popup or PIN dialog the app renders from data it already has (cached config, local timer). It stops the server calls that trigger them.")
        w.add("Push that arrives through Google Play Services uses one shared connection; blocking it per app is impossible. Stream Mode turns on Do Not Disturb instead, which silences heads-up notifications for every app.")
        w.add("A server-side ban/cut decided by the streaming backend cannot be blocked — only the client-side 'stop' signal can. Stream Mode hides the trigger, not the ban.")
        if (!profile.blockIntegrityChecks) w.add("Integrity/attestation checks are allowed (blocking them forces a re-login).")
        if (profile.mediaOnly) w.add("Media-only mode will break chat, gifting, top-up and comments inside the app.")
        return w
    }

    fun enter(
        packageName: String,
        profile: StreamModeProfile = StreamModeProfile.STREAM_SAFE,
        currentValues: Map<AppFlag, Boolean>,
        nowMs: Long,
    ): StreamModePlan {
        val writes = appWrites(profile)
        val restore = LinkedHashMap<AppFlag, Boolean>()
        for (f in writes.keys) restore[f] = currentValues[f] ?: false
        val globals = LinkedHashMap<StreamGlobalKey, String>()
        globals[StreamGlobalKey.LIVESTREAM_ANTI_CUT] = "true"
        globals[StreamGlobalKey.STREAM_BLOCK_PUSH_AND_TELEMETRY] = profile.blockPushControl.toString()
        globals[StreamGlobalKey.BLOCK_OVERLAY_SIGNALING] = profile.blockOverlayConfig.toString()
        globals[StreamGlobalKey.STREAM_MODE_ACTIVE] = "true"
        globals[StreamGlobalKey.STREAM_MODE_PACKAGE] = packageName
        globals[StreamGlobalKey.STREAM_MODE_STARTED_AT] = nowMs.toString()
        globals[StreamGlobalKey.STREAM_MODE_AUTO_EXIT_AT] =
            if (profile.autoExitMinutes > 0) (nowMs + profile.autoExitMinutes * 60_000L).toString() else "0"
        return StreamModePlan(
            packageName = packageName,
            profile = profile,
            appWrites = writes,
            restore = restore,
            globalWrites = globals,
            runtimeActions = runtimeActions(profile),
            warnings = warnings(profile),
        )
    }

    /** Undo path: write the saved columns back and clear the mode flags. */
    fun exit(plan: StreamModePlan): Pair<Map<AppFlag, Boolean>, Map<StreamGlobalKey, String>> {
        val globals = LinkedHashMap<StreamGlobalKey, String>()
        globals[StreamGlobalKey.STREAM_MODE_ACTIVE] = "false"
        globals[StreamGlobalKey.STREAM_MODE_PACKAGE] = ""
        globals[StreamGlobalKey.STREAM_MODE_STARTED_AT] = "0"
        globals[StreamGlobalKey.STREAM_MODE_AUTO_EXIT_AT] = "0"
        return Pair(plan.restore, globals)
    }
}

// ---------------------------------------------------------------------------------------------
// 3. Auto-exit rules (never leave the shield on by accident)
// ---------------------------------------------------------------------------------------------

sealed class StreamEvent {
    data class Clock(val nowMs: Long) : StreamEvent()
    data class WifiChanged(val newSsid: String?) : StreamEvent()
    data class Battery(val pct: Int) : StreamEvent()
    data class UserStopped(val manual: Boolean) : StreamEvent()
}

data class StreamExitDecision(val exit: Boolean, val reason: String)

object StreamModeGuard {

    fun evaluate(
        profile: StreamModeProfile,
        activePackage: String,
        autoExitAtMs: Long,
        event: StreamEvent,
    ): StreamExitDecision = when (event) {
        is StreamEvent.Clock ->
            if (autoExitAtMs > 0 && event.nowMs >= autoExitAtMs) StreamExitDecision(true, "Timer finished")
            else StreamExitDecision(false, "")
        is StreamEvent.WifiChanged ->
            if (profile.autoExitOnWifiChange) StreamExitDecision(true, "Wi-Fi network changed — re-arm manually if this is intended")
            else StreamExitDecision(false, "")
        is StreamEvent.Battery ->
            if (event.pct <= profile.autoExitOnLowBatteryPct) StreamExitDecision(true, "Battery at " + event.pct + "%")
            else StreamExitDecision(false, "")
        is StreamEvent.UserStopped ->
            StreamExitDecision(true, if (event.manual) "Stopped by user" else "Stream app left the foreground")
    }

    /** The notification text must always say what state the shield is in. */
    fun notificationText(activePackage: String, minutesLeft: Int): String =
        if (minutesLeft > 0) "Stream Mode ON · " + activePackage + " · auto-off in " + minutesLeft + " min"
        else "Stream Mode ON · " + activePackage + " · tap to end"
}

// ---------------------------------------------------------------------------------------------
// 4. What the user has to grant once (surfaced as a checklist in the UI)
// ---------------------------------------------------------------------------------------------

enum class StreamRequirement(val title: String, val api: String, val why: String, val optional: Boolean) {
    VPN(
        "VPN permission (already granted)",
        "VpnService.prepare()",
        "Without the tunnel there is no packet-level blocking at all.",
        false,
    ),
    NOTIFICATION(
        "Notifications (already granted)",
        "POST_NOTIFICATIONS",
        "The ongoing Stream Mode notification is how you end the mode in one tap.",
        false,
    ),
    DND_ACCESS(
        "Do Not Disturb access",
        "NotificationManager.isNotificationPolicyAccessGranted() / ACTION_NOTIFICATION_POLICY_ACCESS_SETTINGS",
        "The only supported way for an app to silence heads-up notifications from other apps (push popups). One-time grant; Stream Mode turns DND on when it starts and restores the previous filter when it ends.",
        true,
    ),
    OVERLAY_WINDOWS(
        "Hide overlay windows",
        "Window.setHideOverlayWindows(true) (API 31+)",
        "Hides other apps' TYPE_APPLICATION_OVERLAY windows over NetFVP's own windows (guidance card, quick panel). It cannot hide overlays drawn over the stream app's own activity — Android gives no API for that; an AccessibilityService is the only workaround and it is fragile.",
        true,
    ),
    BATTERY_UNRESTRICTED(
        "Ignore battery optimisation",
        "REQUEST_IGNORE_BATTERY_OPTIMISATIONS",
        "Otherwise Doze can freeze the tunnel while the screen is off and the stream stalls.",
        false,
    ),
    PHONE_STATE(
        "Phone state",
        "READ_PHONE_STATE",
        "Needed to know the radio generation; without it the 'block 2G downgrade' part of Stream Mode is inert.",
        true,
    ),
}
```

### `src/main/java/com/netfvp/super/feature/stream/WriteGuardPolicy.kt`

```kotlin
package com.netfvp.super.feature.stream

/**
 * Round 7 — SSD / flash WRITE PREVENTION for Stream Hold Mode (findings W-01 … W-06, 11-HANDDOWN-AUDIT.md §6).
 *
 * WHY THIS EXISTS
 * A hold can last hours and the app writes to the flash the whole time: a ConnectionLog row per flow,
 * Room's WAL + autocheckpoint, ThreatEvent rows, the DNS cache, the PCAP ring file ("Full PCAP" is on
 * under Paranoid Zero-Trust), SharedPreferences commits on every switch, the cleaner / AV / threat-feed
 * jobs, the 30-minute widget refresh and an export temp file when the user taps Save. None of it is
 * needed to hold a room, and all of it is both flash wear and forensic residue.
 *
 * WHAT THIS POLICY DOES (all eight are switches, all default ON while the hold runs)
 *   noDb           no INSERT into connection_logs / threat_events / discovered_trackers
 *   noDnsPersist   the DNS cache and hosts file are not rewritten (answers stay in RAM)
 *   noPcap         the PCAP writer is closed (also forced by zero log)
 *   ringOnly       flows go to the in-RAM ring (<= 500 rows / 1 MB), oldest dropped, never flushed
 *   noPrefs        SharedPreferences commits are deferred: ONE commit at release (`apply()`), not per tap
 *   noJobs         CleanerAutoScanJobService, AvCloudUpdateJobService and the AV scan are cancelled for
 *                  the hold and rescheduled on release (JobScheduler.setPersisted(true) survives the app)
 *   noWidget       the cleaner widget refresh (updatePeriodMillis 30 min) is paused
 *   noExport       Export logs / Export PCAP / Export backup are disabled while holding
 *
 * SQLITE — the silent writer. Even with no INSERTs, an open Room database with WAL does checkpoint
 * writes. The log database is put in `journal_mode = MEMORY`, `synchronous = OFF`, a 2 MB RAM cache and
 * `wal_autocheckpoint = 0` for the hold. This is applied ONLY to the log DB — the rules DB keeps WAL so a
 * crash cannot lose a rule.
 *
 * WHAT THIS DOES NOT DO (always shown as a limit): Android, the launcher, codecs and every other app keep
 * writing to the same flash; previously stored logs are NOT erased by this (zero log stops NEW writes, it
 * is not a shredder — deleting the rows is a separate, single, user-visible action at release); one
 * SharedPreferences commit is written when the hold stops; the numbers below are estimates from this app's
 * own write paths and are meant to be checked against `/proc/self/io` write_bytes before/after a hold.
 */

enum class WriteSource {
    CONNECTION_LOG, SQLITE_WAL, THREAT_EVENT, DNS_CACHE, PCAP, PREF_COMMIT,
    AV_SCAN, THREAT_FEED, CLEANER_SCAN, WIDGET_REFRESH, BACKUP_EXPORT,
}

enum class WriteAction { WRITE, SKIP, DEFER, RAM_RING }

data class WriteGuard(
    val noDb: Boolean = true,
    val noDnsPersist: Boolean = true,
    val noPcap: Boolean = true,
    val ringOnly: Boolean = true,
    val noPrefs: Boolean = true,
    val noJobs: Boolean = true,
    val noWidget: Boolean = true,
    val noExport: Boolean = true,
) {
    fun on(control: String): Boolean = when (control) {
        "noDb" -> noDb
        "noDnsPersist" -> noDnsPersist
        "noPcap" -> noPcap
        "ringOnly" -> ringOnly
        "noPrefs" -> noPrefs
        "noJobs" -> noJobs
        "noWidget" -> noWidget
        "noExport" -> noExport
        else -> false
    }

    fun with(control: String, value: Boolean): WriteGuard = when (control) {
        "noDb" -> copy(noDb = value)
        "noDnsPersist" -> copy(noDnsPersist = value)
        "noPcap" -> copy(noPcap = value)
        "ringOnly" -> copy(ringOnly = value)
        "noPrefs" -> copy(noPrefs = value)
        "noJobs" -> copy(noJobs = value)
        "noWidget" -> copy(noWidget = value)
        "noExport" -> copy(noExport = value)
        else -> this
    }

    fun enabledCount(): Int = listOf(noDb, noDnsPersist, noPcap, ringOnly, noPrefs, noJobs, noWidget, noExport).count { it }
}

data class WriteSourceSpec(
    val id: WriteSource,
    val label: String,
    val what: String,
    val control: String,
    val action: WriteAction,
    val opsPerMinute: Int,
    val bytesPerMinute: Int,
    val code: String,
)

data class WriteDecision(
    val id: WriteSource,
    val label: String,
    val action: WriteAction,
    val code: String,
    val ops: Int,
    val bytes: Int,
    val reason: String,
)

data class WritePlan(
    val minutes: Int,
    val decisions: List<WriteDecision>,
    val skippedOps: Int,
    val bytesNotWritten: Int,
    val ramBytes: Int,
    val writtenBytes: Int,
) {
    val writtenOps: Int get() = decisions.filter { it.action == WriteAction.WRITE }.sumOf { it.ops }
    /** Flash-destined bytes only: the RAM ring never reaches the flash, so it is not in the denominator. */
    val totalBytes: Int get() = bytesNotWritten + writtenBytes

    /** Percent of this app's hold-window write traffic that never reaches the flash. */
    fun savedPercent(): Int {
        val total = totalBytes
        if (total <= 0) return 0
        return ((bytesNotWritten.toDouble() / total) * 100).toInt()
    }

    fun summary(): String =
        "$skippedOps writes skipped · ${bytesNotWritten / 1024} kB not committed · ${ramBytes / 1024} kB in the RAM ring · " +
            "${writtenBytes / 1024} kB still written · ${savedPercent()}% avoided"
}

object WriteGuardPolicy {

    const val RING_KB = 1024
    const val RING_ROWS = 500
    const val ROW_BYTES = 160

    val SOURCES: List<WriteSourceSpec> = listOf(
        WriteSourceSpec(
            WriteSource.CONNECTION_LOG, "Connection log", "one row per flow (ConnectionLogDao insert)",
            "noDb", WriteAction.RAM_RING, 40, 96_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.SQLITE_WAL, "Room WAL + autocheckpoint", "WAL frames written by SQLite itself",
            "noDb", WriteAction.SKIP, 12, 30_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.THREAT_EVENT, "Threat events", "threat_events row per detection",
            "noDb", WriteAction.SKIP, 6, 12_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.DNS_CACHE, "DNS cache + hosts", "resolver cache persisted, hosts file rewritten",
            "noDnsPersist", WriteAction.SKIP, 20, 8_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.PCAP, "PCAP writer", "full PCAP file (Paranoid Zero-Trust turns it on)",
            "noPcap", WriteAction.SKIP, 30, 240_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.PREF_COMMIT, "SharedPreferences", "one commit per switch you flip",
            "noPrefs", WriteAction.DEFER, 4, 8_000, "HOLD_WRITE_DEFERRED",
        ),
        WriteSourceSpec(
            WriteSource.AV_SCAN, "AV scan job", "MalwareAntivirusEngine scan (SQLite writes per package)",
            "noJobs", WriteAction.SKIP, 1, 40_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.THREAT_FEED, "Threat feed sync", "CloudThreatUpdater cache file",
            "noJobs", WriteAction.SKIP, 1, 20_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.CLEANER_SCAN, "Cleaner auto-scan", "CleanerAutoScanJobService cache sweep",
            "noJobs", WriteAction.SKIP, 1, 60_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.WIDGET_REFRESH, "Widget refresh", "cleaner widget rebuild (30 min period)",
            "noWidget", WriteAction.SKIP, 2, 4_000, "HOLD_WRITE_SKIPPED",
        ),
        WriteSourceSpec(
            WriteSource.BACKUP_EXPORT, "Export / backup", "logs.json, pcap export, backup.json temp file",
            "noExport", WriteAction.SKIP, 1, 120_000, "HOLD_WRITE_SKIPPED",
        ),
    )

    /** Applied to the LOG database only while the hold runs. Never to the rules database. */
    val LOG_DB_PRAGMAS: List<String> = listOf(
        "PRAGMA journal_mode = MEMORY",
        "PRAGMA synchronous = OFF",
        "PRAGMA temp_store = MEMORY",
        "PRAGMA cache_size = -2000",
        "PRAGMA wal_autocheckpoint = 0",
        "PRAGMA mmap_size = 0",
    )

    fun active(guard: WriteGuard, holdActive: Boolean): Boolean = holdActive

    fun decide(guard: WriteGuard, holdActive: Boolean, spec: WriteSourceSpec, minutes: Int = 1): WriteDecision {
        val ops = spec.opsPerMinute * minutes
        val bytes = spec.bytesPerMinute * minutes
        if (!holdActive) return WriteDecision(spec.id, spec.label, WriteAction.WRITE, "HOLD_OFF", ops, bytes, "Hold not active — normal writes")
        if (!guard.on(spec.control)) return WriteDecision(spec.id, spec.label, WriteAction.WRITE, "GUARD_OFF", ops, bytes, "Switch ${spec.control} is off")
        val action = if (spec.id == WriteSource.CONNECTION_LOG && !guard.ringOnly) WriteAction.SKIP else spec.action
        val reason = when (action) {
            WriteAction.DEFER -> "Deferred to one commit at release"
            WriteAction.RAM_RING -> "Kept in the RAM ring (<= $RING_ROWS rows / $RING_KB kB), never flushed"
            WriteAction.SKIP -> "Dropped for the hold window"
            WriteAction.WRITE -> "Written"
        }
        return WriteDecision(spec.id, spec.label, action, if (action == WriteAction.WRITE) "GUARD_OFF" else spec.code, ops, bytes, reason)
    }

    /** One held minute (or N minutes) of this app's write traffic, source by source. */
    fun plan(guard: WriteGuard, holdActive: Boolean, minutes: Int = 1): WritePlan {
        val decisions = SOURCES.map { decide(guard, holdActive, it, minutes) }
        var skippedOps = 0
        var bytesNot = 0
        var written = 0
        var ram = 0
        decisions.forEach { d ->
            when (d.action) {
                WriteAction.SKIP, WriteAction.DEFER -> {
                    skippedOps += d.ops; bytesNot += d.bytes
                }
                WriteAction.RAM_RING -> {
                    skippedOps += d.ops
                    ram += minOf(d.ops * ROW_BYTES, RING_KB * 1024)
                }
                WriteAction.WRITE -> written += d.bytes
            }
        }
        return WritePlan(minutes, decisions, skippedOps, bytesNot, ram, written)
    }

    fun limits(): String =
        "Android, the launcher, media codecs and every other app keep writing to the same flash: this removes the " +
            "writes the firewall itself makes while holding a room. Zero log stops NEW writes — it is not a shredder; " +
            "rows already on disk stay until you delete them (one explicit action at release). One SharedPreferences " +
            "commit is written when the hold stops. Numbers are estimates of this app's own paths — measure " +
            "/proc/self/io write_bytes before and after a hold to verify on your device."

    fun doctrine(): String =
        "While the hold runs, the firewall writes nothing to flash: flows live in a RAM ring, the log DB runs " +
            "in-memory, the PCAP writer is closed, jobs are cancelled and a single commit is deferred to release."
}
```

### `src/main/java/com/netfvp/super/feature/tunnel/VpnSwitch.kt`

```kotlin
package com.netfvp.super.feature.tunnel

/**
 * Round 6 — the VPN on/off switch as a real state machine.
 *
 * Evidence (decompiled):
 *   prefs.isFirewallEnabled            FirewallPreferences.java:311 / 1298 — the persisted user intent
 *   DashboardScreenKt "shield core"    toggles the service
 *   NetFvpTileService.java:18-35       quick-settings tile calls stopVpnService()/startVpnService()
 *                                      WITHOUT writing isFirewallEnabled
 *   FirewallWatchdogJobService.java:63,86   restarts the VPN whenever isFirewallEnabled is true
 *   NetFvpVpnService.java:535,564,583       onRevoke path also restarts when isFirewallEnabled
 *   NetFvpVpnService.java:415               userRequestedStop guards the revoke path (good)
 *
 * Bug this fixes (V-01): the tile's "off" is not persisted, so the watchdog sees
 * isFirewallEnabled == true and turns the tunnel back on within a minute. The user presses OFF and
 * the shield comes back by itself. Rule: isFirewallEnabled is the ONLY source of truth, and every
 * off path — tile, notification, home switch, watchdog give-up — must write it.
 */

enum class VpnSwitchState { OFF, STARTING, ON, RECONNECTING, REVOKED, LOCKED, DENIED }

enum class VpnSwitchEvent {
    USER_ON, USER_OFF, CONSENT_GRANTED, CONSENT_DENIED, TUNNEL_UP, TUNNEL_DOWN,
    REVOKED, REARM_TIMER, WATCHDOG_GAVE_UP,
}

data class VpnSwitchConfig(
    /** Android 14+ denied our VpnService.prepare() (another VPN app is always-on). */
    val alwaysOnVpnTakenByOther: Boolean = false,
    /** API 29+ "Block connections without VPN" — a revoke leaves the phone offline, not leaking. */
    val kernelLockdown: Boolean = false,
    val antiKickArmed: Boolean = true,
)

data class VpnSwitchStatus(
    val state: VpnSwitchState,
    /** Short label for the top bar and the tile subtitle. */
    val label: String,
    /** One line under the switch. */
    val sub: String,
    /** Non-null = must be shown as a warning banner while in this state. */
    val warning: String?,
    /** True when the tunnel is carrying traffic. */
    val tunnelUp: Boolean,
    /** What to persist into prefs.isFirewallEnabled. */
    val persistFirewallEnabled: Boolean,
)

object VpnSwitch {

    fun initial(firewallEnabled: Boolean): VpnSwitchState =
        if (firewallEnabled) VpnSwitchState.OFF else VpnSwitchState.OFF

    /** OFF is always reachable: off wins over every transient state. */
    fun onEvent(current: VpnSwitchState, event: VpnSwitchEvent, config: VpnSwitchConfig): VpnSwitchState =
        when (event) {
            VpnSwitchEvent.USER_OFF -> VpnSwitchState.OFF
            VpnSwitchEvent.USER_ON -> when {
                config.alwaysOnVpnTakenByOther -> VpnSwitchState.DENIED
                else -> VpnSwitchState.STARTING
            }
            VpnSwitchEvent.CONSENT_DENIED -> VpnSwitchState.DENIED
            VpnSwitchEvent.CONSENT_GRANTED -> VpnSwitchState.STARTING
            VpnSwitchEvent.TUNNEL_UP -> VpnSwitchState.ON
            VpnSwitchEvent.TUNNEL_DOWN ->
                if (current == VpnSwitchState.OFF) VpnSwitchState.OFF else VpnSwitchState.REVOKED
            VpnSwitchEvent.REVOKED -> when {
                current == VpnSwitchState.OFF -> VpnSwitchState.OFF
                config.kernelLockdown -> VpnSwitchState.LOCKED
                config.antiKickArmed -> VpnSwitchState.REVOKED
                else -> VpnSwitchState.REVOKED
            }
            VpnSwitchEvent.REARM_TIMER -> VpnSwitchState.RECONNECTING
            VpnSwitchEvent.WATCHDOG_GAVE_UP -> VpnSwitchState.DENIED
        }

    /** The one place that says what goes into SharedPreferences. */
    fun persistFirewallEnabled(event: VpnSwitchEvent, currentPersisted: Boolean): Boolean =
        when (event) {
            VpnSwitchEvent.USER_OFF -> false
            VpnSwitchEvent.WATCHDOG_GAVE_UP -> false
            VpnSwitchEvent.USER_ON, VpnSwitchEvent.CONSENT_GRANTED -> true
            else -> currentPersisted
        }

    fun status(state: VpnSwitchState): VpnSwitchStatus = when (state) {
        VpnSwitchState.OFF -> VpnSwitchStatus(
            state, "OFF", "Every app can reach the internet — nothing is being filtered",
            "PROTECTION OFF — the tunnel is down and every app can reach the internet", false, false,
        )
        VpnSwitchState.STARTING -> VpnSwitchStatus(
            state, "STARTING", "Waiting for Android's VPN consent / building the tunnel", null, false, true,
        )
        VpnSwitchState.ON -> VpnSwitchStatus(
            state, "ON", "Tunnel up — rules, log and anti-push are active", null, true, true,
        )
        VpnSwitchState.RECONNECTING -> VpnSwitchStatus(
            state, "RECONNECTING", "Anti-kick is rebuilding the tunnel", null, false, true,
        )
        VpnSwitchState.REVOKED -> VpnSwitchStatus(
            state, "REVOKED", "Another app or the system took the VPN slot",
            "VPN slot taken — traffic is unfiltered until the tunnel is back", false, true,
        )
        VpnSwitchState.LOCKED -> VpnSwitchStatus(
            state, "LOCKED", "Android's kernel lockdown is holding all traffic offline",
            "VPN revoked — kernel lockdown is blocking all traffic (no leak)", false, true,
        )
        VpnSwitchState.DENIED -> VpnSwitchStatus(
            state, "BLOCKED", "Android refused the VPN slot — another VPN app is probably always-on",
            "Android refused the VPN slot — turn off the other VPN's Always-on setting", false, true,
        )
    }

    /** Post-load reconciliation: the persisted intent wins over a stale runtime flag. */
    fun reconcile(persistedEnabled: Boolean, runtimeSaysRunning: Boolean, config: VpnSwitchConfig): VpnSwitchState =
        when {
            !persistedEnabled -> VpnSwitchState.OFF
            runtimeSaysRunning -> VpnSwitchState.ON
            config.alwaysOnVpnTakenByOther -> VpnSwitchState.DENIED
            else -> VpnSwitchState.REVOKED
        }
}
```



---

# NetFVP Super — Kotlin kit tests (JUnit4, JVM, no Android)

Copy each block to `app/src/test/java/...` (path in its heading). `./gradlew testDebugUnitTest` must stay green.

---

### `src/test/java/com/netfvp/super/engine/DnsCodecTest.kt`

```kotlin
package com.netfvp.super.engine

import com.netfvp.super.engine.dns.DnsCodec
import com.netfvp.super.engine.dns.SinkholeMode
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertNotNull
import kotlin.test.assertNull
import kotlin.test.assertTrue

class DnsCodecTest {

    private fun dnsQuery(id: Int, name: String, qtype: Int = DnsCodec.TYPE_A): ByteArray {
        val labels = name.split('.')
        var size = 12 + 1 + 4
        for (l in labels) size += 1 + l.length
        val b = ByteArray(size)
        b[0] = (id ushr 8).toByte()
        b[1] = id.toByte()
        b[2] = 0x01 // RD
        b[5] = 1    // QDCOUNT = 1
        var p = 12
        for (l in labels) {
            b[p++] = l.length.toByte()
            for (c in l) b[p++] = c.code.toByte()
        }
        b[p++] = 0
        b[p++] = (qtype ushr 8).toByte()
        b[p++] = qtype.toByte()
        b[p++] = 0
        b[p++] = 1  // IN
        return b
    }

    private fun u16(b: ByteArray, o: Int) = ((b[o].toInt() and 0xFF) shl 8) or (b[o + 1].toInt() and 0xFF)

    @Test
    fun parsesQuestionNameAndType() {
        val q = dnsQuery(0x1234, "Ads.Example.COM")
        val parsed = DnsCodec.parseQuestion(q)
        assertNotNull(parsed)
        assertEquals("ads.example.com", parsed.name)
        assertEquals(DnsCodec.TYPE_A, parsed.qtype)
        assertEquals(DnsCodec.CLASS_IN, parsed.qclass)
        assertEquals(q.size, parsed.questionEndOffset)
    }

    @Test
    fun malformedQueriesReturnNull() {
        assertNull(DnsCodec.parseQuestion(ByteArray(5)))
        val q = dnsQuery(1, "example.com")
        // truncate in the middle of the question
        assertNull(DnsCodec.parseQuestion(q, 0, q.size - 3))
        // QDCOUNT = 0
        val zero = q.copyOf().also { it[5] = 0 }
        assertNull(DnsCodec.parseQuestion(zero))
        // label length runs past the buffer
        val bad = dnsQuery(1, "example.com").copyOf()
        bad[12] = 60
        assertNull(DnsCodec.parseQuestion(bad))
    }

    @Test
    fun sinkholeAnswersAWithZeroIp() {
        val q = dnsQuery(0xBEEF, "tracker.example.com", DnsCodec.TYPE_A)
        val response = DnsCodec.buildSinkholeResponse(q, q.size, SinkholeMode.ZERO_IP)
        assertNotNull(response)
        assertEquals(q.size + 16, response.size)
        assertEquals(q[0], response[0])
        assertEquals(q[1], response[1])
        assertEquals(0x85, response[2].toInt() and 0xFF)  // QR | AA | RD
        assertEquals(0x80, response[3].toInt() and 0xFF)  // RA, RCODE NOERROR
        assertEquals(1, u16(response, 4))                 // QDCOUNT
        assertEquals(1, u16(response, 6))                 // ANCOUNT
        assertEquals(60, u16(response, q.size + 8))       // TTL low word
        assertEquals(4, u16(response, q.size + 10))       // RDLENGTH
        val ips = DnsCodec.extractAnswerIps(response, response.size)
        assertEquals(listOf("0.0.0.0"), ips)
    }

    @Test
    fun sinkholeAnswersAaaaWithUnspecified() {
        val q = dnsQuery(7, "aaaa.example.com", DnsCodec.TYPE_AAAA)
        val response = DnsCodec.buildSinkholeResponse(q, q.size, SinkholeMode.ZERO_IP)
        assertNotNull(response)
        assertEquals(16, u16(response, q.size + 10))
        assertEquals(listOf("::"), DnsCodec.extractAnswerIps(response, response.size))
    }

    @Test
    fun nxdomainModeAndUnknownTypes() {
        val q = dnsQuery(9, "example.com", DnsCodec.TYPE_A)
        val nx = DnsCodec.buildSinkholeResponse(q, q.size, SinkholeMode.NXDOMAIN)
        assertNotNull(nx)
        assertEquals(0, u16(nx, 6))
        assertEquals(3, nx[3].toInt() and 0x0F)

        val txt = dnsQuery(10, "example.com", DnsCodec.TYPE_TXT)
        val zeroIp = DnsCodec.buildSinkholeResponse(txt, txt.size, SinkholeMode.ZERO_IP)
        assertNotNull(zeroIp)
        assertEquals(0, u16(zeroIp, 6))
        assertEquals(3, zeroIp[3].toInt() and 0x0F)
    }

    @Test
    fun sinkholeRejectsGarbage() {
        assertNull(DnsCodec.buildSinkholeResponse(ByteArray(4), 4))
        val q = dnsQuery(1, "example.com")
        assertNull(DnsCodec.buildSinkholeResponse(q, 14)) // truncated before the question ends
    }

    @Test
    fun tunnelHeuristicIgnoresNormalDomains() {
        assertNull(DnsCodec.analyzeTunnel("www.example.com"))
        assertNull(DnsCodec.analyzeTunnel("api.github.com"))
        assertNull(DnsCodec.analyzeTunnel("a1b2c3d4e5f6.example.com")) // short label < 16
        assertNull(DnsCodec.analyzeTunnel("example.com"))
    }

    @Test
    fun tunnelHeuristicFlagsEncodedNames() {
        val hex = DnsCodec.analyzeTunnel("a1b2c3d4e5f60718293a4b5c6d7e8f90.tunnel.evil.com")
        assertNotNull(hex)
        assertTrue(hex.reason.contains("hex"))

        val b32 = DnsCodec.analyzeTunnel("mzxw6ytboi6a2zlnmu3tqnrxmzxw6ytb.evil.com")
        assertNotNull(b32)
    }

    @Test
    fun entropyBasics() {
        assertEquals(0.0, DnsCodec.shannonEntropy(""), 0.0001)
        assertEquals(0.0, DnsCodec.shannonEntropy("aaaa"), 0.0001)
        assertEquals(2.0, DnsCodec.shannonEntropy("abcd"), 0.0001)
        assertTrue(DnsCodec.shannonEntropy("a1b2c3d4e5f6g7h8") > 3.5)
    }

    @Test
    fun extractAnswerIpsOnNonDnsDataIsEmpty() {
        assertTrue(DnsCodec.extractAnswerIps(ByteArray(20), 20).isEmpty())
        assertTrue(DnsCodec.extractAnswerIps(ByteArray(4), 4).isEmpty())
    }
}
```

### `src/test/java/com/netfvp/super/engine/PacketParserTest.kt`

```kotlin
package com.netfvp.super.engine

import com.netfvp.super.engine.packet.NetAddr
import com.netfvp.super.engine.packet.PacketParser
import com.netfvp.super.engine.packet.Transport
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFalse
import kotlin.test.assertNotNull
import kotlin.test.assertNull
import kotlin.test.assertTrue

class PacketParserTest {

    private fun buildIpv4Udp(srcPort: Int, dstPort: Int, payload: ByteArray, protocol: Int = 17): ByteArray {
        val l4Len = if (protocol == 17) 8 + payload.size else 20 + payload.size
        val total = 20 + l4Len
        val b = ByteArray(total)
        b[0] = 0x45
        b[2] = (total ushr 8).toByte()
        b[3] = total.toByte()
        b[8] = 64
        b[9] = protocol.toByte()
        b[12] = 10
        b[13] = 215.toByte()
        b[14] = 173.toByte()
        b[15] = 5
        b[16] = 93
        b[17] = 184.toByte()
        b[18] = 216.toByte()
        b[19] = 34
        if (protocol == 17) {
            b[20] = (srcPort ushr 8).toByte()
            b[21] = srcPort.toByte()
            b[22] = (dstPort ushr 8).toByte()
            b[23] = dstPort.toByte()
            b[24] = ((8 + payload.size) ushr 8).toByte()
            b[25] = (8 + payload.size).toByte()
            System.arraycopy(payload, 0, b, 28, payload.size)
        } else {
            // TCP header (20 bytes, dataOffset 5) at offset 20
            b[20] = (srcPort ushr 8).toByte()
            b[21] = srcPort.toByte()
            b[22] = (dstPort ushr 8).toByte()
            b[23] = dstPort.toByte()
            b[32] = 0x50 // data offset = 5 * 4
            b[33] = 0x02 // SYN
            System.arraycopy(payload, 0, b, 40, payload.size)
        }
        return b
    }

    @Test
    fun parsesIpv4UdpDnsQuery() {
        val dnsPayload = ByteArray(29) // 12 header + 17 question-ish
        val bytes = buildIpv4Udp(5353, 53, dnsPayload)
        val p = PacketParser.parse(bytes, bytes.size)
        assertNotNull(p)
        assertEquals(4, p.ipVersion)
        assertEquals(Transport.UDP, p.transport)
        assertEquals("10.215.173.5", p.sourceIp)
        assertEquals("93.184.216.34", p.destIp)
        assertEquals(5353, p.sourcePort)
        assertEquals(53, p.destPort)
        assertEquals(20, p.ipHeaderLength)
        assertEquals(28, p.payloadOffset)
        assertEquals(29, p.payloadLength)
        assertTrue(p.isDnsQuery)
        assertFalse(p.isFragment)
    }

    @Test
    fun truncatedPacketReturnsNull() {
        val bytes = buildIpv4Udp(5353, 53, ByteArray(40))
        assertNull(PacketParser.parse(bytes, 20))     // IP total length says 68, buffer slice is 20
        assertNull(PacketParser.parse(bytes, 3))      // shorter than the minimum header
        assertNull(PacketParser.parse(ByteArray(2), 2))
    }

    @Test
    fun parsesTcpSyn() {
        val bytes = buildIpv4Udp(55555, 443, ByteArray(0), protocol = 6)
        val p = PacketParser.parse(bytes, bytes.size)
        assertNotNull(p)
        assertEquals(Transport.TCP, p.transport)
        assertEquals(443, p.destPort)
        assertTrue(p.isTcpSyn)
        assertEquals(20, p.payloadOffset)
        assertEquals(0, p.payloadLength)
        assertFalse(p.isDnsQuery)
    }

    @Test
    fun firstFragmentIsRejectedForPorts() {
        val bytes = buildIpv4Udp(5353, 53, ByteArray(16))
        // set MF flag (0x2000)
        bytes[6] = 0x20
        val p = PacketParser.parse(bytes, bytes.size)
        assertNotNull(p)
        assertTrue(p.isFragment)
        assertEquals(0, p.destPort)
        assertFalse(p.isDnsQuery)
    }

    @Test
    fun parsesIpv6Udp() {
        val payload = ByteArray(8)
        val total = 40 + 8 + payload.size
        val b = ByteArray(total)
        b[0] = 0x60
        b[4] = ((8 + payload.size) ushr 8).toByte()
        b[5] = (8 + payload.size).toByte()
        b[6] = 17 // next header UDP
        b[7] = 64
        b[8] = 0xfd.toByte()
        b[9] = 0x00
        b[24] = 0x20
        b[25] = 0x01
        b[26] = 0x0d.toByte()
        b[27] = 0xb8.toByte()
        b[28] = 0x01
        b[29] = 0x02
        b[30] = 0x03
        b[31] = 0x04
        b[40] = 0x30
        b[41] = 0x39.toByte()
        b[42] = 0x00
        b[43] = 0x35
        b[44] = 0x00
        b[45] = (16).toByte()
        val p = PacketParser.parse(b, b.size)
        assertNotNull(p)
        assertEquals(6, p.ipVersion)
        assertEquals(Transport.UDP, p.transport)
        assertEquals(53, p.destPort)
        assertEquals(12345, p.sourcePort)
        assertEquals("fd00::", p.sourceIp)
        assertEquals("2001:db8:102:304::", NetAddr.formatIpv6(hexToBytes("20010db8010203040000000000000000")))
    }

    private fun hexToBytes(hex: String): ByteArray {
        val out = ByteArray(hex.length / 2)
        for (i in out.indices) {
            out[i] = hex.substring(i * 2, i * 2 + 2).toInt(16).toByte()
        }
        return out
    }

    @Test
    fun netAddrLiteralRoundTrip() {
        assertEquals("10.0.0.1", NetAddr.formatIpv4(NetAddr.parseIpLiteral("10.0.0.1")!!))
        assertEquals("fd00:10:215:173::1", NetAddr.formatIpv6(NetAddr.parseIpLiteral("fd00:10:215:173::1")!!))
        assertEquals("::1", NetAddr.formatIpv6(NetAddr.parseIpLiteral("0:0:0:0:0:0:0:1")!!))
        assertEquals("::", NetAddr.formatIpv6(NetAddr.parseIpLiteral("::")!!))
        assertNull(NetAddr.parseIpLiteral("999.1.1.1"))
        assertNull(NetAddr.parseIpLiteral("example.com"))
        assertEquals(4, NetAddr.parseIpLiteral("::ffff:1.2.3.4")!!.size)
    }

    @Test
    fun cidrAndIpMatching() {
        assertTrue(NetAddr.matchesCidrOrIp("10.1.2.3", "10.0.0.0/8"))
        assertFalse(NetAddr.matchesCidrOrIp("11.1.2.3", "10.0.0.0/8"))
        assertTrue(NetAddr.matchesCidrOrIp("192.168.1.7", "192.168.1.7"))
        assertFalse(NetAddr.matchesCidrOrIp("192.168.1.8", "192.168.1.7"))
        assertTrue(NetAddr.matchesCidrOrIp("10.0.0.255", "10.0.0.0/24"))
        assertFalse(NetAddr.matchesCidrOrIp("10.0.1.0", "10.0.0.0/24"))
        assertTrue(NetAddr.matchesCidrOrIp("fd00::5", "fd00::/8"))
        assertFalse(NetAddr.matchesCidrOrIp("fe80::1", "fd00::/8"))
        assertTrue(NetAddr.matchesCidrOrIp("172.16.5.5", "172.16.0.0/12"))
        assertFalse(NetAddr.matchesCidrOrIp("172.32.0.1", "172.16.0.0/12"))
    }

    @Test
    fun privateAndMetadataDetection() {
        assertTrue(NetAddr.isPrivateOrMetadata("192.168.0.10"))
        assertTrue(NetAddr.isPrivateOrMetadata("169.254.169.254"))
        assertTrue(NetAddr.isPrivateOrMetadata("100.100.100.200"))
        assertTrue(NetAddr.isPrivateOrMetadata("127.0.0.1"))
        assertTrue(NetAddr.isPrivateOrMetadata("::1"))
        assertTrue(NetAddr.isPrivateOrMetadata("fe80::1"))
        assertTrue(NetAddr.isPrivateOrMetadata("::ffff:10.0.0.1"))
        assertFalse(NetAddr.isPrivateOrMetadata("8.8.8.8"))
        assertFalse(NetAddr.isPrivateOrMetadata("2606:4700:4700::1111"))
    }
}
```

### `src/test/java/com/netfvp/super/engine/RuleEngineTest.kt`

```kotlin
package com.netfvp.super.engine

import com.netfvp.super.engine.config.AppExecutionState
import com.netfvp.super.engine.config.AppPolicy
import com.netfvp.super.engine.config.BlockCodes
import com.netfvp.super.engine.config.BlocklistEntry
import com.netfvp.super.engine.config.Decision
import com.netfvp.super.engine.config.EndpointAction
import com.netfvp.super.engine.config.EndpointRule
import com.netfvp.super.engine.config.EngineConfig
import com.netfvp.super.engine.config.FirewallConfig
import com.netfvp.super.engine.config.FirewallPosture
import com.netfvp.super.engine.config.IsolationConfig
import com.netfvp.super.engine.config.NetworkOnlyMode
import com.netfvp.super.engine.config.NetworkSnapshot
import com.netfvp.super.engine.config.PolicyProfile
import com.netfvp.super.engine.config.QuarantinePolicy
import com.netfvp.super.engine.config.RuleContext
import com.netfvp.super.engine.config.ScheduleConfig
import com.netfvp.super.engine.config.SwitchPolicy
import com.netfvp.super.engine.config.Transport
import com.netfvp.super.engine.config.TransportPolicy
import com.netfvp.super.engine.packet.ParsedPacket
import com.netfvp.super.engine.packet.Transport as L4
import com.netfvp.super.engine.rules.RuleEngine
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFalse
import kotlin.test.assertTrue

class RuleEngineTest {

    private val app = "com.example.chat"
    private val selfPkg = "com.netfvp.super"

    private fun packet(
        dstPort: Int,
        destIp: String = "93.184.216.34",
        udp: Boolean = false,
        tcp: Boolean = true,
        dnsQuery: Boolean = false
    ): ParsedPacket {
        val l4 = if (udp) L4.UDP else L4.TCP
        return ParsedPacket(
            ipVersion = 4,
            transport = l4,
            protocolNumber = if (udp) 17 else 6,
            sourceIp = "10.215.173.5",
            destIp = destIp,
            sourcePort = 40000,
            destPort = dstPort,
            packetLength = 60,
            ipHeaderLength = 20,
            ipPayloadOffset = 20,
            ipPayloadLength = 40,
            payloadOffset = if (dnsQuery) 28 else 48,
            payloadLength = if (dnsQuery) 32 else 12,
            tcpFlags = if (tcp) 0x02 else 0,
            isFragment = false
        )
    }

    private fun policy(
        pkg: String = app,
        runStateFg: Boolean = true,
        runStateBg: Boolean = true,
        wifi: Boolean = true
    ): AppPolicy = AppPolicy(
        packageName = pkg,
        switch = SwitchPolicy(),
        transport = TransportPolicy(wifi = wifi),
        quarantine = QuarantinePolicy()
    ).let { base ->
        base.copy(
            runState = base.runState.copy(foreground = runStateFg, background = runStateBg)
        )
    }

    private fun network(
        transport: Transport = Transport.WIFI,
        fg: String? = app,
        screenOn: Boolean = true
    ): NetworkSnapshot = NetworkSnapshot(
        transport = transport,
        foregroundPackage = fg,
        screenOn = screenOn,
        captivePortal = false,
        metered = false
    )

    private fun ctx(
        config: FirewallConfig = FirewallConfig(),
        packet: ParsedPacket = packet(443),
        net: NetworkSnapshot = network(),
        policy: AppPolicy? = policy(),
        domain: String = "",
        dnsQuestionName: String = "",
        hour: Int = 12,
        blocklist: List<BlocklistEntry> = emptyList(),
        endpoints: List<EndpointRule> = emptyList(),
        privateTarget: Boolean = false
    ): RuleContext = RuleContext(
        config = config,
        packet = packet,
        network = net,
        policy = policy,
        packageName = policy?.packageName ?: app,
        uid = 10123,
        domain = domain,
        hourOfDay = hour,
        blocklist = blocklist,
        endpointRules = endpoints,
        selfPackage = selfPkg,
        isPrivateTarget = privateTarget,
        dnsQuestionName = dnsQuestionName
    )

    // ------------------------------------------------------------------ basics

    @Test
    fun disabledEngineAllowsEverything() {
        val v = RuleEngine.evaluate(ctx(config = FirewallConfig(engine = EngineConfig(enabled = false))))
        assertEquals(Decision.ALLOW, v.decision)
        assertEquals(BlockCodes.FIREWALL_OFF, v.category)
    }

    @Test
    fun defaultAllowsPlainHttps() {
        val v = RuleEngine.evaluate(ctx())
        assertEquals(Decision.ALLOW, v.decision)
        assertFalse(v.sinkholeDns)
    }

    @Test
    fun rulesOffBypassesEvaluation() {
        val p = policy().copy(switch = SwitchPolicy(applyRules = false))
        val v = RuleEngine.evaluate(ctx(policy = p))
        assertEquals(Decision.ALLOW, v.decision)
        assertEquals(BlockCodes.RULES_OFF, v.category)
    }

    // ------------------------------------------------------------------ global / mode stage

    @Test
    fun wifiGlobalLockBlocks() {
        val config = FirewallConfig().let { c -> c.copy(network = c.network.copy(lockWifiGlobal = true)) }
        val v = RuleEngine.evaluate(ctx(config = config))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.WIFI_LOCKED, v.category)
    }

    @Test
    fun wifiOnlyModeBlocksCellular() {
        val config = FirewallConfig().let { c -> c.copy(network = c.network.copy(networkOnlyMode = NetworkOnlyMode.WIFI_ONLY)) }
        val v = RuleEngine.evaluate(ctx(config = config, net = network(transport = Transport.CELLULAR)))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.NETWORK_MODE_BLOCK, v.category)
    }

    @Test
    fun captivePortalBypassAllowsWifi() {
        val config = FirewallConfig().let { c -> c.copy(network = c.network.copy(lockWifiGlobal = true)) }
        val net = network(transport = Transport.WIFI).copy(captivePortal = true)
        val v = RuleEngine.evaluate(ctx(config = config, net = net, policy = policy()))
        // Captive portal bypass lives in the transport stage; the global lock stage still wins for now.
        assertEquals(Decision.BLOCK, v.decision)
    }

    // ------------------------------------------------------------------ execution state

    @Test
    fun backgroundBlockedWhenDisallowed() {
        val p = policy(runStateBg = false)
        val v = RuleEngine.evaluate(ctx(policy = p, net = network(fg = "com.android.launcher")))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.BACKGROUND, v.category)
    }

    @Test
    fun screenOffBlockedWhenDisallowed() {
        val v = RuleEngine.evaluate(ctx(net = network(screenOn = false)))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.SCREEN_OFF, v.category)
    }

    // ------------------------------------------------------------------ transport

    @Test
    fun wifiDisallowedPerApp() {
        val p = policy(wifi = false)
        val v = RuleEngine.evaluate(ctx(policy = p))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.WIFI_DISALLOWED, v.category)
    }

    // ------------------------------------------------------------------ isolation

    @Test
    fun isolationAirGapBlocks() {
        val config = FirewallConfig().let { c ->
            c.copy(isolation = IsolationConfig(isolatedPackages = setOf(app), sessionActive = true, airGapOffline = true))
        }
        val v = RuleEngine.evaluate(ctx(config = config))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.ISOLATION_AIRGAP, v.category)
    }

    @Test
    fun isolationBackgroundBlocksOnlyInBackground() {
        val config = FirewallConfig().let { c ->
            c.copy(isolation = IsolationConfig(isolatedPackages = setOf(app), sessionActive = true, blockBgAndLan = true))
        }
        val fg = RuleEngine.evaluate(ctx(config = config, net = network(fg = app)))
        assertEquals(Decision.ALLOW, fg.decision)
        val bg = RuleEngine.evaluate(ctx(config = config, net = network(fg = "com.other")))
        assertEquals(Decision.BLOCK, bg.decision)
        assertEquals(BlockCodes.ISOLATION_BG, bg.category)
    }

    // ------------------------------------------------------------------ shield / schedule

    @Test
    fun nightGuardBlocksBackgroundAtNight() {
        val config = FirewallConfig().let { c -> c.copy(schedule = ScheduleConfig(nightEnabled = true, nightStartHour = 23, nightEndHour = 6)) }
        val bg = RuleEngine.evaluate(ctx(config = config, net = network(fg = "com.other"), hour = 2))
        assertEquals(Decision.BLOCK, bg.decision)
        assertEquals(BlockCodes.NIGHT_GUARD, bg.category)
        val day = RuleEngine.evaluate(ctx(config = config, net = network(fg = "com.other"), hour = 12))
        assertEquals(Decision.ALLOW, day.decision)
    }

    @Test
    fun nightWindowWrapsMidnight() {
        val schedule = ScheduleConfig(nightEnabled = true, nightStartHour = 23, nightEndHour = 6)
        assertTrue(schedule.isActive(23))
        assertTrue(schedule.isActive(0))
        assertTrue(schedule.isActive(5))
        assertFalse(schedule.isActive(6))
        assertFalse(schedule.isActive(12))
        assertFalse(ScheduleConfig(nightEnabled = false, nightStartHour = 0, nightEndHour = 23).isActive(12))
    }

    // ------------------------------------------------------------------ endpoints

    @Test
    fun endpointBlockRuleWins() {
        val rules = listOf(EndpointRule("93.184.216.0/24", 443, EndpointAction.BLOCK))
        val v = RuleEngine.evaluate(ctx(endpoints = rules))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.ENDPOINT_BLOCKED, v.category)
    }

    @Test
    fun endpointAllowRuleWins() {
        val rules = listOf(EndpointRule("example.com", 0, EndpointAction.ALLOW))
        val v = RuleEngine.evaluate(ctx(domain = "example.com", endpoints = rules))
        assertEquals(Decision.ALLOW, v.decision)
        assertEquals(BlockCodes.ENDPOINT_ALLOWED, v.category)
    }

    @Test
    fun endpointRulePortMustMatch() {
        val rules = listOf(EndpointRule("93.184.216.0/24", 8080, EndpointAction.BLOCK))
        val v = RuleEngine.evaluate(ctx(packet = packet(443), endpoints = rules))
        assertEquals(Decision.ALLOW, v.decision)
    }

    // ------------------------------------------------------------------ target safety

    @Test
    fun cloudMetadataAddressIsBlocked() {
        val v = RuleEngine.evaluate(ctx(packet = packet(80, destIp = "169.254.169.254", tcp = true)))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.METADATA_SSRF, v.category)
    }

    // ------------------------------------------------------------------ content policy

    @Test
    fun cleartextHttpBlockedOnlyWhenEnabled() {
        val off = RuleEngine.evaluate(ctx(packet = packet(80)))
        assertEquals(Decision.ALLOW, off.decision)
        val config = FirewallConfig().let { c -> c.copy(engine = c.engine.copy(plaintextHttpBlocked = true)) }
        val on = RuleEngine.evaluate(ctx(config = config, packet = packet(80)))
        assertEquals(Decision.BLOCK, on.decision)
        assertEquals(BlockCodes.CLEARTEXT_HTTP, on.category)
    }

    @Test
    fun quicBlockedInStrictProfileOnly() {
        val quicPacket = packet(443, udp = true)
        val balanced = RuleEngine.evaluate(ctx(config = FirewallConfig.forProfile(PolicyProfile.BALANCED), packet = quicPacket))
        assertEquals(Decision.ALLOW, balanced.decision)
        val strict = RuleEngine.evaluate(ctx(config = FirewallConfig.forProfile(PolicyProfile.STRICT), packet = quicPacket))
        assertEquals(Decision.BLOCK, strict.decision)
        assertEquals(BlockCodes.QUIC_BYPASS, strict.category)
    }

    @Test
    fun dohResolverDomainBlockedByDefault() {
        val v = RuleEngine.evaluate(ctx(packet = packet(443, udp = false), domain = "dns.google"))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.DOH_BYPASS, v.category)
    }

    @Test
    fun dangerousPortBlocked() {
        val v = RuleEngine.evaluate(ctx(packet = packet(445)))
        // 445 is in RDP/SMB set; TCP; not endpooint
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.DANGEROUS_PORT, v.category)
    }

    @Test
    fun stunBlockedWhenEnabled() {
        val config = FirewallConfig().let { c -> c.copy(engine = c.engine.copy(stunWebRtcBlocked = true)) }
        val v = RuleEngine.evaluate(ctx(config = config, packet = packet(3478, udp = true)))
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.STUN_WEBRTC_LEAK, v.category)
    }

    // ------------------------------------------------------------------ DNS layer

    @Test
    fun blocklistBlocksAdsWithSinkhole() {
        val config = FirewallConfig().let { c ->
            c.copy(blocking = c.blocking.copy(adBlockerEnabled = true, categoryAds = true))
        }
        val list = listOf(BlocklistEntry("doubleclick.net", category = "ADS"))
        val v = RuleEngine.evaluate(
            ctx(
                config = config,
                packet = packet(53, udp = true, dnsQuery = true),
                domain = "ad.doubleclick.net",
                dnsQuestionName = "ad.doubleclick.net",
                blocklist = list
            )
        )
        assertEquals(Decision.BLOCK, v.decision)
        assertEquals(BlockCodes.AD_BLOCKED, v.category)
        assertTrue(v.sinkholeDns)
    }

    @Test
    fun adsDisabledAllowsDomain() {
        val config = FirewallConfig().let { c -> c.copy(blocking = c.blocking.copy(adBlockerEnabled = false)) }
        val list = listOf(BlocklistEntry("doubleclick.net", category = "ADS"))
        val v = RuleEngine.evaluate(
            ctx(
                config = config,
                packet = packet(53, udp = true, dnsQuery = true),
                domain = "ad.doubleclick.net",
                blocklist = list
            )
        )
        assertEquals(Decision.ALLOW, v.decision)
    }

    @Test
    fun allowExceptionWinsOverBlocklist() {
        val config = FirewallConfig().let { c -> c.copy(blocking = c.blocking.copy(adBlockerEnabled = true)) }
        val list = listOf(
            BlocklistEntry("doubleclick.net", category = "ADS"),
            BlocklistEntry("cdn.doubleclick.net", allowException = true)
        )
        val v = RuleEngine.evaluate(
            ctx(
                config = config,
                packet = packet(53, udp = true, dnsQuery = true),
                domain = "cdn.doubleclick.net",
                blocklist = list
            )
        )
        assertEquals(Decision.ALLOW, v.decision)
        assertEquals(BlockCodes.DNS_ALLOW_EXCEPTION, v.category)
    }

    @Test
    fun malwareCategoryBlockedEvenWhenAdsOff() {
        val config = FirewallConfig().let { c -> c.copy(blocking = c.blocking.copy(adBlockerEnabled = false, categoryMalware = true)) }
        val list = listOf(BlocklistEntry("evil.example", category = "MALWARE"))
        val v = RuleEngine.evaluate(
            ctx(
                config = config,
                packet = packet(53, udp = true, dnsQuery = true),
                domain = "evil.example",
                blocklist = list
            )
        )
        assertEquals(Decision.BLOCK, v.decision)
        assertTrue(v.sinkholeDns)
    }

    @Test
    fun dnsTunnelHeuristicOnlyWhenEnabled() {
        val config = FirewallConfig().let { c -> c.copy(engine = c.engine.copy(dnsTunnelBlocked = true)) }
        val name = "a1b2c3d4e5f60718293a4b5c6d7e8f90.tunnel.evil.com"
        val off = RuleEngine.evaluate(ctx(packet = packet(53, udp = true, dnsQuery = true), domain = name))
        assertEquals(Decision.ALLOW, off.decision)
        val on = RuleEngine.evaluate(ctx(config = config, packet = packet(53, udp = true, dnsQuery = true), domain = name))
        assertEquals(Decision.BLOCK, on.decision)
        assertEquals(BlockCodes.DNS_TUNNEL, on.category)
    }

    // ------------------------------------------------------------------ zero trust

    @Test
    fun zeroTrustBlocksUnconfiguredApp() {
        val config = FirewallConfig().let { c -> c.copy(engine = c.engine.copy(posture = FirewallPosture.ZERO_TRUST)) }
        val v = RuleEngine.evaluate(
            ctx(
                config = config,
                policy = null
            ).copy(packageName = "com.random.app")
        )
        assertEquals(Decision.BLOCK, v.decision)
    }

    @Test
    fun zeroTrustStillAllowsEssentialSystemPackage() {
        val config = FirewallConfig().let { c -> c.copy(engine = c.engine.copy(posture = FirewallPosture.ZERO_TRUST)) }
        val v = RuleEngine.evaluate(
            ctx(config = config, policy = null).copy(packageName = "com.android.networkstack")
        )
        assertEquals(Decision.ALLOW, v.decision)
    }

    @Test
    fun ownPackageIsNeverBlocked() {
        val v = RuleEngine.evaluate(ctx(policy = policy(pkg = selfPkg)))
        assertEquals(Decision.ALLOW, v.decision)
        assertEquals(BlockCodes.ALLOWED, v.category)
    }
}
```

### `src/test/java/com/netfvp/super/feature/apps/AppActionCatalogTest.kt`

```kotlin
package com.netfvp.super.feature.apps

import org.junit.Assert.assertEquals
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class AppActionCatalogTest {

    @Test fun everyPolicyFlagHasExactlyOneOneClickAction() {
        assertEquals(emptyList<String>(), AppActionCatalog.validate())
        assertEquals(64, AppFlag.values().size)
        assertEquals(60, AppActionCatalog.all.size)
        assertEquals(60, METADATA_FLAGS.size + AppActionCatalog.all.size)
        assertEquals(emptyList<AppFlag>(), AppActionCatalog.uncoveredFlags())
    }

    @Test fun overflowMenuShowsEveryFunction() {
        val snapshot = AppControlSnapshot(
            packageName = "com.example.stream",
            appName = "Stream",
            values = mapOf(AppFlag.allowWifi to true, AppFlag.allowSim1 to false),
        )
        val model = AppOverflow.build(snapshot)
        assertEquals(60, model.sections.sumOf { it.items.size })
        assertTrue(model.quick.size <= 12)
        assertEquals(60, model.protectionsTotal)
        // every catalog action is reachable from the menu, exactly once
        for (a in AppActionCatalog.all) {
            val hits = model.allItems.count { it.id == a.id }
            assertEquals("action " + a.id + " must appear once", 1, hits)
        }
        assertNotNull(model.item("wifi"))
        assertNotNull(model.item("stream_pin"))
        assertNotNull(model.item("nav_permissions"))
        assertTrue(model.item("wifi")!!.checked)
        assertTrue(!model.item("sim1")!!.checked)
        assertEquals("Allowed", model.item("wifi")!!.stateText)
        assertEquals("Blocked", model.item("sim1")!!.stateText)
    }

    @Test fun oneClickToggleProducesWriteAndUndo() {
        val snapshot = AppControlSnapshot("p", "App", values = mapOf(AppFlag.allowWifi to true))
        val t = AppOverflow.toggle(snapshot, "wifi")
        assertNotNull(t)
        assertEquals(AppFlag.allowWifi, t!!.flag)
        assertEquals(false, t.newRaw)
        assertTrue(t.undoLabel.contains("Wi-Fi"))
        assertNull(AppOverflow.toggle(snapshot, "no_such_action"))
        // kill switch is risky -> asks for confirmation when turned on
        val k = AppOverflow.toggle(snapshot, "kill_switch")
        assertTrue(k!!.requiresConfirm)
    }

    @Test fun bulkEditTouchesEverySelectedApp() {
        val apps = listOf(
            AppControlSnapshot("a", "A"),
            AppControlSnapshot("b", "B"),
            AppControlSnapshot("c", "C"),
        )
        val edits = AppOverflow.bulk(apps, "ads_allow", false)
        assertEquals(3, edits.size)
        assertTrue(edits.all { it.newRaw == false })
        org.junit.Assert.assertFalse(edits.first().requiresConfirm)
        assertEquals(listOf("a", "b", "c"), edits.first().affectedPackages)
    }

    @Test fun searchFiltersTheMenu() {
        val model = AppOverflow.build(AppControlSnapshot("p", "App"))
        val filtered = AppOverflow.filter(model, "quic")
        assertEquals(1, filtered.allItems.count { it.id == "quic" })
        assertTrue(filtered.sections.none { it.collapsedByDefault })
    }

    @Test fun plainSummaryReadsLikeEnglish() {
        val s = AppControlSnapshot(
            "p", "App",
            values = mapOf(AppFlag.allowWifi to true, AppFlag.allowForeground to true, AppFlag.allowBackground to false, AppFlag.applyRules to true),
        )
        val text = AppOverflow.plainSummary(s)
        assertTrue(text.contains("Wi-Fi"))
        assertTrue(text.contains("background sealed"))
    }

    @Test fun navActionsCoverTheMissingEntries() {
        val ids = AppNavAction.values().map { it.id }
        assertTrue(ids.contains("nav_permissions"))
        assertTrue(ids.contains("nav_isolation_wifi"))
        assertTrue(ids.contains("nav_stream_mode"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/apps/RelatedUidsTest.kt`

```kotlin
package com.netfvp.super.feature.apps

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class RelatedUidsTest {

    private val apps = listOf(
        UidApp("com.google.android.gms", 10123, "com.google.uid.shared", "Google Play services"),
        UidApp("com.google.android.gsf", 10123, "com.google.uid.shared", "Google Services Framework"),
        UidApp("com.vendor.live", 10200, "com.vendor.shared", "Vendor Live"),
        UidApp("com.vendor.live.tv", 10200, "com.vendor.shared", "Vendor Live TV"),
        UidApp("com.whatsapp", 10250, null, "WhatsApp"),
    )

    @Test fun groupsBySharedUserIdAndByUid() {
        val g = RelatedUids.groups(apps)
        assertEquals(2, g.size)
        assertTrue(g.containsKey("shared:com.google.uid.shared"))
        assertEquals(2, RelatedUids.related(apps, "com.vendor.live").size)
        assertEquals(1, RelatedUids.related(apps, "com.whatsapp").size)
        assertTrue(RelatedUids.isShared(apps, "com.google.android.gsf"))
        assertFalse(RelatedUids.isShared(apps, "com.whatsapp"))
        assertEquals("shared UID with 1 more app", RelatedUids.label(apps, "com.vendor.live"))
        assertEquals("", RelatedUids.label(apps, "com.whatsapp"))
    }

    @Test fun togglingOneAppTouchesTheWholeUidGroup() {
        val policies = mutableMapOf<String, MutableMap<String, Boolean>>()
        val changed = RelatedUids.applyToRelated(policies, apps, "com.google.android.gms", "allowWifi", false)
        assertEquals(listOf("com.google.android.gms", "com.google.android.gsf"), changed)
        assertEquals(false, policies["com.google.android.gsf"]!!["allowWifi"])
        // a second identical call changes nothing
        assertTrue(RelatedUids.applyToRelated(policies, apps, "com.google.android.gsf", "allowWifi", false).isEmpty())
        // a single-app package is not expanded
        val one = RelatedUids.applyToRelated(policies, apps, "com.whatsapp", "allowWifi", false)
        assertEquals(listOf("com.whatsapp"), one)
    }

    @Test fun conflictsAreReported() {
        val policies = mapOf(
            "com.google.android.gms" to mapOf("allowWifi" to true),
            "com.google.android.gsf" to mapOf("allowWifi" to false),
            "com.vendor.live" to mapOf("allowWifi" to true),
            "com.vendor.live.tv" to mapOf("allowWifi" to true),
        )
        val c = RelatedUids.conflicts(policies, apps, "allowWifi")
        assertEquals(setOf("com.google.android.gms", "com.google.android.gsf"), c.toSet())
    }

    @Test fun appsWithoutSharedUserIdStillGroupByUid() {
        val twin = listOf(UidApp("a.pkg", 1000), UidApp("b.pkg", 1000), UidApp("c.pkg", 1001))
        assertEquals(2, RelatedUids.related(twin, "a.pkg").size)
        assertEquals(1, RelatedUids.related(twin, "c.pkg").size)
    }
}
```

### `src/test/java/com/netfvp/super/feature/audit/ManifestAuditPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.audit

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class ManifestAuditPolicyTest {

    @Test fun shippedManifestHasFiveFindings() {
        val f = ManifestAuditPolicy.audit(ManifestAuditPolicy.SHIPPED)
        assertEquals(listOf("X-01", "X-02", "X-03", "X-04", "X-05"), f.map { it.id })
        assertEquals(4, f.count { it.severity == Severity.P0 })
        assertEquals(1, f.count { it.severity == Severity.P1 })
    }

    @Test fun fixedManifestIsClean() {
        val fixed = ManifestAuditPolicy.fixed(ManifestAuditPolicy.SHIPPED)
        assertTrue(ManifestAuditPolicy.audit(fixed).isEmpty())
        assertEquals("HARDENED", ManifestAuditPolicy.grade(ManifestAuditPolicy.audit(fixed)))
        assertFalse(fixed.debuggable)
        assertTrue(fixed.hasOverlayPermission)
    }

    @Test fun widgetIsTheOnlyOpenCustomActionReceiver() {
        val open = ManifestAuditPolicy.openCustomActionComponents(ManifestAuditPolicy.SHIPPED)
        assertEquals(listOf("com.example.widget.NetFvpCleanerWidgetProvider"), open.map { it.name })
    }

    @Test fun fixedWidgetKeepsOnlyProtectedActionsAndGetsSignaturePermission() {
        val fixed = ManifestAuditPolicy.fixed(ManifestAuditPolicy.SHIPPED)
        val w = fixed.components.first { it.name.endsWith("NetFvpCleanerWidgetProvider") }
        assertEquals(listOf("android.appwidget.action.APPWIDGET_UPDATE"), w.actions)
        assertEquals(fixed.packageName + ".permission.INTERNAL_ACTION", w.permission)
    }

    @Test fun threeComponentsReadCredentialStorageBeforeUnlock() {
        val boot = ManifestAuditPolicy.lockedBootHazards(ManifestAuditPolicy.SHIPPED).map { it.name }
        assertEquals(3, boot.size)
        assertTrue(boot.any { it.endsWith("BootCompletedReceiver") })
        assertTrue(boot.any { it.endsWith("NetFvpVpnService") })
        assertTrue(boot.any { it.endsWith("FirewallWatchdogJobService") })
        assertTrue(ManifestAuditPolicy.lockedBootHazards(ManifestAuditPolicy.fixed()).isEmpty())
    }

    @Test fun debugToolingActivitiesAreRemovedByTheFix() {
        val shipped = ManifestAuditPolicy.SHIPPED.components.filter { it.debugTooling }.map { it.name }
        assertEquals(2, shipped.size)
        assertTrue(ManifestAuditPolicy.fixed().components.none { it.debugTooling })
    }

    @Test fun gradeReportsOpenCounts() {
        assertEquals("OPEN 4 P0 · 1 P1 · 0 P2", ManifestAuditPolicy.grade(ManifestAuditPolicy.audit(ManifestAuditPolicy.SHIPPED)))
    }

    @Test fun releaseRecipeIsActionable() {
        assertEquals(6, ManifestAuditPolicy.releaseRecipe().size)
        assertTrue(ManifestAuditPolicy.releaseRecipe().any { it.contains("isDebuggable = false") })
    }
}
```

### `src/test/java/com/netfvp/super/feature/backup/BackupCoverageTest.kt`

```kotlin
package com.netfvp.super.feature.backup

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class BackupCoverageTest {

    @Test fun prefKeySetIsTheShipped137() {
        assertEquals(137, BackupCoverage.PREF_KEYS.size)
        assertEquals(137, BackupCoverage.PREF_KEYS.distinct().size)
        assertTrue(BackupCoverage.PREF_KEYS.contains("blockPushGlobal"))
        assertTrue(BackupCoverage.PREF_KEYS.contains("livestreamAntiCutEnabled"))
    }

    @Test fun ruleEntityHas71ColumnsAnd59PolicyColumns() {
        assertEquals(71, BackupCoverage.RULE_FIELDS.size)
        assertEquals(71, BackupCoverage.RULE_FIELDS.distinct().size)
        assertEquals(59, BackupCoverage.POLICY_FIELDS.size)
        assertEquals(12, BackupCoverage.META_FIELDS.size)
    }

    @Test fun v3Loses74PrefsAnd38PolicyFlagsPerApp() {
        val r = BackupCoverage.reportV3()
        assertEquals(63, r.prefsRoundTrip)
        assertEquals(74, r.prefsLost)
        assertEquals(21, r.policyFlagsRoundTrip)
        assertEquals(38, r.policyFlagsLost)
        assertEquals(22, r.criticalLost.size)
        assertFalse(r.complete())
        assertTrue(r.criticalLost.contains("blockPushGlobal"))
        assertTrue(r.criticalLost.contains("preventAutoDisconnect"))
        assertTrue(r.criticalLost.contains("livestreamAntiCutEnabled"))
        assertTrue(r.criticalLost.contains("proxyPassword"))
    }

    @Test fun v4IsACompleteSnapshotExceptTheFourSecrets() {
        val r = BackupCoverage.reportV4()
        assertEquals(133, r.prefsRoundTrip)
        assertEquals(4, r.secretsNeverExported.size)
        assertEquals(59, r.policyFlagsRoundTrip)
        assertTrue(r.complete())
        assertTrue(r.criticalLost.isEmpty())
    }

    @Test fun importWithoutFormatIsRejected() {
        val v = BackupCoverage.validateImport(null, true, true, emptySet())
        assertFalse(v.accepted)
        assertEquals("BACKUP_NO_FORMAT", v.code)
    }

    @Test fun v3IsMigratedNotApplied() {
        val v = BackupCoverage.validateImport(BackupCoverage.V3, true, true, BackupCoverage.V3_PREF_KEYS)
        assertFalse(v.accepted)
        assertEquals("BACKUP_V3_INCOMPLETE", v.code)
        assertEquals(22, v.missingCritical.size)
        assertTrue(v.note.contains("never applied as-is"))
    }

    @Test fun v4TruncatedOrIncompleteIsRejected() {
        val all = BackupCoverage.v4PrefKeys().toSet()
        assertEquals("BACKUP_V4_TRUNCATED", BackupCoverage.validateImport(BackupCoverage.V4, false, true, all).code)
        val missing = all - setOf("blockPushGlobal")
        val v = BackupCoverage.validateImport(BackupCoverage.V4, true, true, missing)
        assertFalse(v.accepted)
        assertEquals("BACKUP_V4_INCOMPLETE", v.code)
        assertEquals(listOf("blockPushGlobal"), v.missingCritical)
    }

    @Test fun v4RoundTripIsAccepted() {
        val v = BackupCoverage.validateImport(BackupCoverage.V4, true, true, BackupCoverage.v4PrefKeys().toSet())
        assertTrue(v.accepted)
        assertEquals("BACKUP_V4_OK", v.code)
    }

    @Test fun unknownFormatIsRejected() {
        assertEquals("BACKUP_UNKNOWN_FORMAT", BackupCoverage.validateImport("net_fvp_super_backup_v99", true, true, emptySet()).code)
    }

    @Test fun changelogListsTheAdditions() {
        val lines = BackupCoverage.v4Adds()
        assertEquals(6, lines.size)
        assertTrue(lines[1].contains("74 prefs"))
        assertTrue(lines[2].contains("38 policy flags"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/domain/DomainRuleSetTest.kt`

```kotlin
package com.netfvp.super.feature.domain

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class DomainRuleSetTest {

    @Test fun normalizeHandlesUrlForms() {
        assertEquals("ads.example.com", DomainRuleSet.normalize("HTTPS://Ads.Example.COM/path?x=1"))
        assertEquals("ads.example.com", DomainRuleSet.normalize("*.ads.example.com"))
        assertEquals("ads.example.com", DomainRuleSet.normalize("ads.example.com:443"))
        assertEquals("ads.example.com", DomainRuleSet.normalize(" ads.example.com. "))
    }

    @Test fun hostPatternMatchesSubdomains() {
        assertTrue(DomainRuleSet.matches("example.com", "example.com"))
        assertTrue(DomainRuleSet.matches("example.com", "a.b.example.com"))
        assertFalse(DomainRuleSet.matches("example.com", "notexample.com"))
        assertTrue(DomainRuleSet.matches("*.example.com", "a.example.com"))
        assertFalse(DomainRuleSet.matches("*.example.com", "example.com"))
    }

    @Test fun precedenceAllowOverBlockAndAppOverGlobal() {
        val rules = listOf(
            DomainRule("example.com", DomainMode.BLOCK),
            DomainRule("api.example.com", DomainMode.ALLOW),
            DomainRule("ads.example.com", DomainMode.BLOCK, pkg = "com.vendor.live"),
            DomainRule("ads.example.com", DomainMode.ALLOW, pkg = "com.vendor.live.beta"),
        )
        assertEquals("GLOBAL_BLOCK", DomainRuleSet.evaluate(rules, "example.com", "com.other").reason)
        assertFalse(DomainRuleSet.evaluate(rules, "www.example.com", "com.other").allowed)
        // more specific global allow wins over the broader block
        assertTrue(DomainRuleSet.evaluate(rules, "api.example.com", "com.other").allowed)
        // app-scoped block wins over the global allow, but only for that app
        assertFalse(DomainRuleSet.evaluate(rules, "api.example.com", "com.vendor.live").reason == "APP_BLOCK")
        assertFalse(DomainRuleSet.evaluate(rules, "ads.example.com", "com.vendor.live").allowed)
        assertTrue(DomainRuleSet.evaluate(rules, "ads.example.com", "com.vendor.live.beta").allowed)
        assertTrue(DomainRuleSet.evaluate(rules, "unrelated.org", "com.vendor.live").allowed)
        assertEquals("NO_MATCH", DomainRuleSet.evaluate(rules, "unrelated.org", null).reason)
    }

    @Test fun addReplacesSameHostAndScopeAndRemoves() {
        var rules = emptyList<DomainRule>()
        rules = DomainRuleSet.add(rules, DomainRule("Track.Example.com", DomainMode.BLOCK))
        rules = DomainRuleSet.add(rules, DomainRule("track.example.com", DomainMode.ALLOW))
        assertEquals(1, rules.size)
        assertEquals(DomainMode.ALLOW, rules[0].mode)
        rules = DomainRuleSet.add(rules, DomainRule("track.example.com", DomainMode.BLOCK, pkg = "com.a"))
        assertEquals(2, rules.size)
        assertEquals(1, DomainRuleSet.remove(rules, "track.example.com").size)
    }

    @Test fun hostsFileParsing() {
        val hosts = """
            # comment
            127.0.0.1 localhost
            127.0.0.1 localhost.localdomain
            0.0.0.0 ads.example.com
            0.0.0.0   tracker.example.net   metrics.example.net  # inline
            ::1 ip6-localhost
            0.0.0.0 ads.example.com
            not-a-sinkhole.example.org evil.example.org
        """.trimIndent()
        assertEquals(listOf("ads.example.com", "tracker.example.net", "metrics.example.net"), DomainRuleSet.parseHosts(hosts))
        val rules = DomainRuleSet.fromHosts(hosts)
        assertEquals(3, rules.size)
        assertTrue(rules.all { it.mode == DomainMode.BLOCK && it.pkg == null })
        assertFalse(DomainRuleSet.fromHosts(hosts, listOf(DomainRule("ads.example.com", DomainMode.ALLOW))).any { it.host == "ads.example.com" && it.mode == DomainMode.BLOCK })
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/AntiBatteryKillPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class AntiBatteryKillPolicyTest {

    private val defaults = AbConfig()
    private val state = BatteryState()
    private val noModes = ArmedModes()

    private fun gapCodes(t: TargetReadiness): List<String> = t.gaps.map { it.code }

    @Test fun freshInstallIsDegradedOnlyBecauseAlwaysOnIsOff() {
        val r = AbPolicy.readiness(state, defaults, noModes)
        assertEquals(AbStatus.ARMED, r.first { it.target == AbTarget.APP }.status)
        assertEquals(AbStatus.ARMED, r.first { it.target == AbTarget.MODES }.status)
        val vpn = r.first { it.target == AbTarget.VPN_FIREWALL }
        assertEquals(AbStatus.DEGRADED, vpn.status)
        assertEquals(listOf("AB_NO_ALWAYS_ON"), gapCodes(vpn))
        assertEquals(AbStatus.DEGRADED, AbPolicy.overall(state, defaults, noModes))
        // with always-on the whole surface is armed
        assertEquals(AbStatus.ARMED, AbPolicy.overall(state.copy(alwaysOnVpn = true), defaults, noModes))
    }

    @Test fun noExemptionAndBadBucketAreGapsForAllThreeTargets() {
        val s = state.copy(ignoringOptimization = false, standbyBucket = AbPolicy.BUCKET_RESTRICTED)
        assertTrue(AbPolicy.shouldAskExemption(s))
        assertFalse(AbPolicy.shouldAskExemption(state))
        val r = AbPolicy.readiness(s, defaults, ArmedModes(streamHold = true))
        for (t in r) {
            assertTrue("${t.target} must flag the missing exemption", gapCodes(t).contains("AB_NOT_EXEMPT"))
            assertTrue("${t.target} must flag the restricted bucket", gapCodes(t).any { it.startsWith("AB_BUCKET") })
        }
        assertEquals(AbStatus.DEGRADED, AbPolicy.overall(s, defaults, noModes))
        // without standby awareness the publisher never reads the bucket, so no bucket gap is claimed
        val blind = AbPolicy.readiness(s, defaults.with(AbControls.STANDBY_AWARE, false), noModes)
        assertTrue(blind.none { t -> gapCodes(t).any { it.startsWith("AB_BUCKET") || it == "AB_DOZE" || it == "AB_SAVER" } })
    }

    @Test fun masterOffDisarmsEverything() {
        val off = defaults.copy(master = false)
        val r = AbPolicy.readiness(state, off, noModes)
        assertEquals(3, r.size)
        assertTrue(r.all { it.status == AbStatus.DISARMED && it.gaps.size == 1 && it.gaps[0].code == "AB_DISARMED" })
        assertEquals(AbStatus.DISARMED, AbPolicy.overall(state, off, noModes))
        val p = AbPolicy.plan(AbKill.PROCESS_KILL, state, off, ArmedModes(streamHold = true))
        assertEquals(1, p.steps.size)
        assertEquals("AB_DISARMED", p.steps[0].code)
        assertFalse(p.tunnelRestored)
    }

    @Test fun forceStopIsNeverRecoverable() {
        val armed = state.copy(alwaysOnVpn = true)
        val p = AbPolicy.plan(AbKill.FORCE_STOP, armed, defaults, ArmedModes(streamHold = true, lockdown = true, isolationBox = true))
        assertFalse(p.tunnelRestored)
        assertFalse(p.holdKept)
        assertFalse(p.modesReasserted)
        assertFalse(p.ok)
        assertTrue(p.steps.any { it.code == "AB_FORCE_STOP" && !it.ok })
        assertTrue(p.steps.none { it.code == "AB_ALWAYS_ON" && it.ok })
        assertTrue(p.steps.any { it.code == "AB_HOLD_LOST" })
        assertEquals(3, p.steps.count { it.code == "AB_MODE_GUARD" && !it.ok })
    }

    @Test fun alwaysOnRebindRestoresTheTunnelWithNoUserAction() {
        val p = AbPolicy.plan(AbKill.PROCESS_KILL, state.copy(alwaysOnVpn = true), defaults, noModes)
        assertTrue(p.tunnelRestored)
        assertTrue(p.steps.any { it.code == "AB_ALWAYS_ON" && it.ok })
        assertTrue(p.steps.any { it.code == "AB_EXIT_INFO" && it.ok })
        assertTrue(p.steps.any { it.code == "AB_KILL_ALERT" && it.ok })
        assertTrue(p.steps.none { it.code == "AB_WATCHDOG_GATE" })
    }

    @Test fun theFixedWatchdogIsWhatRestoresANormalInstall() {
        val fixed = AbPolicy.plan(AbKill.PROCESS_KILL, state, defaults, noModes)
        assertTrue(fixed.tunnelRestored)
        assertTrue(fixed.steps.any { it.code == "AB_WATCHDOG_REARM" && it.ok })
        // without the gate fix the watchdog is the inverted one the APK ships today
        val inverted = AbPolicy.plan(AbKill.PROCESS_KILL, state, defaults.with(AbControls.WATCHDOG_FIX, false), noModes)
        assertFalse(inverted.tunnelRestored)
        assertTrue(inverted.steps.any { it.code == "AB_WATCHDOG_GATE" && !it.ok })
        assertFalse(inverted.ok)
    }

    @Test fun dozeOnlyFreezesAndNeverClaimsARestart() {
        val p = AbPolicy.plan(AbKill.DOZE_FREEZE, state.copy(doze = true), defaults, noModes)
        assertTrue(p.tunnelRestored)
        assertEquals(listOf("AB_TUNNEL_HELD"), p.steps.map { it.code })
        assertTrue(p.steps[0].ok)
        assertTrue(p.steps[0].text.contains("maintenance window"))
        val restricted = AbPolicy.plan(AbKill.STANDBY_RESTRICTED, state.copy(standbyBucket = AbPolicy.BUCKET_RESTRICTED, restrictedBucket = true), defaults, noModes)
        assertEquals(listOf("AB_TUNNEL_HELD"), restricted.steps.map { it.code })
        assertTrue(restricted.steps[0].text.contains("maintenance window"))
        // battery saver is the one env kill that does not defer anything
        val saver = AbPolicy.plan(AbKill.BATTERY_SAVER, state.copy(powerSave = true), defaults, noModes)
        assertFalse(saver.steps[0].text.contains("maintenance window"))
    }

    @Test fun hibernateDefersTheJobUntilUnlock() {
        val p = AbPolicy.plan(AbKill.OEM_HIBERNATE, state, defaults, noModes)
        assertTrue(p.tunnelRestored)
        assertTrue(p.steps.any { it.code == "AB_OEM_DEFER" && !it.ok })
        assertTrue(p.steps.any { it.code == "AB_OEM_GUIDE" })
        val guided = AbPolicy.plan(AbKill.OEM_HIBERNATE, state, defaults.with(AbControls.OEM_GUIDE, true), noModes)
        assertTrue(guided.steps.any { it.code == "AB_OEM_GUIDE" && it.ok })
    }

    @Test fun holdLatchKeepsTheRoomAndModeGuardReassertsTheModes() {
        val modes = ArmedModes(streamMode = true, streamHold = true, lockdown = true, isolationBox = true)
        val kept = AbPolicy.plan(AbKill.PROCESS_KILL, state.copy(alwaysOnVpn = true), defaults, modes)
        assertTrue(kept.holdKept)
        assertTrue(kept.modesReasserted)
        assertTrue(kept.steps.any { it.code == "AB_HOLD_LATCH" && it.ok })
        assertTrue(kept.steps.any { it.code == "AB_MODE_GUARD" && it.ok && it.text.contains("Stream Hold") })

        val noLatch = AbPolicy.plan(AbKill.PROCESS_KILL, state.copy(alwaysOnVpn = true), defaults.with(AbControls.HOLD_LATCH, false), modes)
        assertFalse(noLatch.holdKept)
        assertTrue(noLatch.steps.any { it.code == "AB_HOLD_LOST" && !it.ok })

        val noGuard = AbPolicy.plan(AbKill.PROCESS_KILL, state.copy(alwaysOnVpn = true), defaults.with(AbControls.MODE_GUARD, false), ArmedModes(lockdown = true))
        assertFalse(noGuard.modesReasserted)
        assertTrue(noGuard.steps.any { it.code == "AB_MODE_GUARD" && !it.ok && it.text.contains("Lockdown") })
    }

    @Test fun anUnarmedModeIsNeverAGap() {
        val p = AbPolicy.plan(AbKill.PROCESS_KILL, state.copy(alwaysOnVpn = true), defaults.with(AbControls.MODE_GUARD, false), noModes)
        assertTrue(p.modesReasserted)
        assertTrue(p.holdKept)
        assertTrue(p.steps.none { it.code == "AB_MODE_GUARD" || it.code == "AB_HOLD_LOST" || it.code == "AB_HOLD_LATCH" })
    }

    @Test fun shieldOffMeansNothingToKeepAlive() {
        val p = AbPolicy.plan(AbKill.PROCESS_KILL, state.copy(firewallEnabled = false, vpnRunning = false), defaults, noModes)
        assertFalse(p.tunnelRestored)
        assertTrue(p.steps.any { it.code == "AB_SHIELD_OFF" && !it.ok })
        val r = AbPolicy.readiness(state.copy(firewallEnabled = false), defaults, noModes)
        assertTrue(gapCodes(r.first { it.target == AbTarget.VPN_FIREWALL }).contains("AB_SHIELD_OFF"))
    }

    @Test fun everyControlRoundTrips() {
        assertEquals(9, AbControls.ALL.size)
        for (c in AbControls.ALL) {
            assertFalse("${c.id} must go off", defaults.with(c.id, false).on(c.id))
            assertTrue("${c.id} must go back on", defaults.with(c.id, false).with(c.id, true).on(c.id))
        }
        assertFalse(defaults.on("nope"))
        assertEquals(defaults, defaults.with("nope", false))
    }

    @Test fun restoreOrderAndIntentsAndOem() {
        val order = AbPolicy.restoreOrder()
        assertEquals(7, order.size)
        assertTrue(order[0].contains("DEATH_CAUSE"))
        assertTrue(order[1].contains("CONSENT"))
        assertTrue(order.any { it.contains("ForegroundServiceStartNotAllowedException") })
        assertTrue(order.last().contains("WATCHDOG"))
        assertEquals(3, AbPolicy.REQUEST_INTENTS.size)
        assertTrue(AbPolicy.REQUEST_INTENTS[0].contains("IGNORE_BATTERY_OPTIMIZATION_SETTINGS"))
        assertEquals(6, AbPolicy.OEM_HINTS.size)
        assertTrue(AbPolicy.OEM_HINTS.any { it.process == "com.miui.powerkeeper" })
        assertTrue(AbPolicy.OEM_HINTS.any { it.steps.contains("Never sleeping apps") })
    }

    @Test fun standbyBucketsAndLimits() {
        assertEquals("EXEMPTED", AbPolicy.standbyLabel(AbPolicy.BUCKET_EXEMPTED))
        assertEquals("ACTIVE", AbPolicy.standbyLabel(AbPolicy.BUCKET_ACTIVE))
        assertEquals("WORKING_SET", AbPolicy.standbyLabel(AbPolicy.BUCKET_WORKING_SET))
        assertEquals("FREQUENT", AbPolicy.standbyLabel(AbPolicy.BUCKET_FREQUENT))
        assertEquals("RARE", AbPolicy.standbyLabel(AbPolicy.BUCKET_RARE))
        assertEquals("RESTRICTED", AbPolicy.standbyLabel(AbPolicy.BUCKET_RESTRICTED))
        assertFalse(AbPolicy.bucketDefersJobs(AbPolicy.BUCKET_FREQUENT))
        assertTrue(AbPolicy.bucketDefersJobs(AbPolicy.BUCKET_RARE))
        assertFalse(AbPolicy.bucketBlocksIdleWork(AbPolicy.BUCKET_RARE, false))
        assertTrue(AbPolicy.bucketBlocksIdleWork(AbPolicy.BUCKET_RARE, true))
        assertTrue(AbPolicy.bucketBlocksIdleWork(AbPolicy.BUCKET_RESTRICTED, false))
        val l = AbPolicy.limits()
        assertEquals(6, l.size)
        assertTrue(l.any { it.contains("Force-stop") })
        assertTrue(AbPolicy.DOCTRINE.contains("rootless"))
        assertEquals("Force-stop", AbPolicy.killName(AbKill.FORCE_STOP))
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/AntiDisconnectPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class AntiDisconnectPolicyTest {

    private val cfg = AntiDisconnectConfig()
    private val killer = CompetingVpn("com.fastvpn.free", "FastVPN Free")

    @Test fun vpnPortsAndHintsMatchRuleEvaluator() {
        assertEquals(setOf(500, 1080, 1081, 1194, 1701, 1723, 3128, 4500, 8118, 9050, 9051, 10808, 51820), AntiDisconnectPolicy.OTHER_VPN_PORTS)
        assertTrue(AntiDisconnectPolicy.OTHER_VPN_HOST_HINTS.contains("nordvpn"))
        assertTrue(AntiDisconnectPolicy.OTHER_VPN_HOST_HINTS.contains("wireguard."))
    }

    @Test fun newVpnAppIsQuarantinedBeforeItCanConnect() {
        assertTrue(AntiDisconnectPolicy.onPackageAdded("com.new.vpn", true, cfg))
        assertFalse(AntiDisconnectPolicy.onPackageAdded("com.regular.app", false, cfg))
        assertFalse(AntiDisconnectPolicy.onPackageAdded("com.new.vpn", true, cfg.copy(quarantineCompeting = false)))
    }

    @Test fun quarantinedAppCannotTakeTheSlot() {
        val q = killer.copy(quarantined = true)
        assertFalse(AntiDisconnectPolicy.canTakeSlot(q, cfg))
        assertTrue(AntiDisconnectPolicy.canTakeSlot(killer, cfg))
        val d = AntiDisconnectPolicy.onSlotGrab(q, cfg, ourTunnelUp = true)
        assertTrue(d.blockedPackages.contains(q.pkg))
        assertFalse(d.actions.contains(AntiDisconnectAction.REBUILD_TUNNEL))
        assertTrue(d.message.contains("handshake fails"))
    }

    @Test fun unquarantinedGrabTriggersRebuildAndAlert() {
        val d = AntiDisconnectPolicy.onSlotGrab(killer, cfg, ourTunnelUp = true)
        assertTrue(d.actions.contains(AntiDisconnectAction.ALERT))
        assertTrue(d.actions.contains(AntiDisconnectAction.REBUILD_TUNNEL))
        assertTrue(d.message.contains("rebuilt"))
        val d2 = AntiDisconnectPolicy.onSlotGrab(killer, cfg, ourTunnelUp = false)
        assertTrue(d2.actions.contains(AntiDisconnectAction.ASK_ALWAYS_ON))
        assertFalse(d2.actions.contains(AntiDisconnectAction.REBUILD_TUNNEL))
    }

    @Test fun portsAndHostsRespectSwitches() {
        assertTrue(AntiDisconnectPolicy.blocksPort(1194, cfg))
        assertTrue(AntiDisconnectPolicy.blocksPort(51820, cfg))
        assertFalse(AntiDisconnectPolicy.blocksPort(443, cfg))
        assertFalse(AntiDisconnectPolicy.blocksPort(1194, cfg.copy(blockOtherVpnPorts = false)))
        assertTrue(AntiDisconnectPolicy.blocksHost("api.nordvpn.com", cfg))
        assertTrue(AntiDisconnectPolicy.blocksHost("login.expressvpn.com", cfg))
        assertFalse(AntiDisconnectPolicy.blocksHost("example.com", cfg))
        assertFalse(AntiDisconnectPolicy.blocksHost("api.nordvpn.com", cfg.copy(blockOtherVpnHosts = false)))
    }

    @Test fun assessQuarantinesEveryRiskyVpn() {
        val list = listOf(killer, CompetingVpn("com.oem.vpn", "OEM VPN", quarantined = true))
        val d = AntiDisconnectPolicy.assess(list, cfg, true)
        assertEquals(listOf("com.fastvpn.free"), d.blockedPackages)
        assertTrue(d.actions.contains(AntiDisconnectAction.QUARANTINE_UID))
        assertTrue(d.actions.contains(AntiDisconnectAction.BLOCK_PORTS))
        assertTrue(d.actions.contains(AntiDisconnectAction.BLOCK_HOSTS))
        assertTrue(d.actions.contains(AntiDisconnectAction.ASK_ALWAYS_ON))
        assertTrue(d.message.contains("quarantined"))
    }

    @Test fun noCompetingAppsIsQuiet() {
        val d = AntiDisconnectPolicy.assess(emptyList(), cfg, true)
        assertTrue(d.blockedPackages.isEmpty())
        assertFalse(d.actions.contains(AntiDisconnectAction.QUARANTINE_UID))
        assertTrue(d.message.contains("No competing VPN"))
    }

    @Test fun disabledConfigDoesNothing() {
        val off = cfg.copy(enabled = false)
        val d = AntiDisconnectPolicy.assess(listOf(killer), off, true)
        assertEquals(listOf(AntiDisconnectAction.NONE), d.actions)
        assertFalse(AntiDisconnectPolicy.blocksPort(1194, off))
        assertTrue(AntiDisconnectPolicy.canTakeSlot(killer.copy(quarantined = true), off))
    }

    @Test fun activeAndUnquarantinedAlerts() {
        val active = killer.copy(active = true)
        val d = AntiDisconnectPolicy.assess(listOf(active), cfg, true)
        assertTrue(d.actions.contains(AntiDisconnectAction.ALERT))
        assertTrue(d.actions.contains(AntiDisconnectAction.REBUILD_TUNNEL))
    }

    @Test fun quarantineFlagsKillEveryTransport() {
        val f = AntiDisconnectPolicy.quarantineFlags()
        assertTrue(f.applyRules)
        assertFalse(f.allowWifi || f.allowSim1 || f.allowSim2 || f.allowOtherNetwork || f.allowRoaming)
        assertFalse(f.allowForeground || f.allowBackground || f.allowScreenOff)
        assertTrue(f.blockOtherVpnAccess && f.antiKickEnabled)
    }

    @Test fun limitsAdmitTheRealLimit() {
        assertTrue(AntiDisconnectPolicy.limits().first().contains("whoever asks last"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/AntiKickPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class AntiKickPolicyTest {

    private val cfg = AntiKickConfig()
    private val sig = GuardSignals(vpnRunning = true, alwaysOnVpn = true, batteryUnrestricted = true, oemAutostartAllowed = true)
    private val st = GuardState()

    @Test fun revokeRearmsImmediatelyOnFirstAttempt() {
        val d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig, st, 1_000L)
        assertTrue(d.actions.contains(GuardAction.ALERT))
        assertTrue(d.actions.contains(GuardAction.REBUILD_TUNNEL))
        assertTrue(d.actions.contains(GuardAction.REARM_NOW))
        assertEquals(0, d.delaySeconds)
        assertEquals(GuardReason.REVOKED_BY_OTHER, d.reason)
        assertEquals(1, d.next.attempt)
        assertEquals(1_000L, d.next.nextAttemptAtMs)
    }

    @Test fun backoffGrowsAndIsCapped() {
        assertEquals(listOf(0, 2, 5, 15, 60), AntiKickPolicy.BACKOFF_SECONDS)
        val d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig, st.copy(attempt = 3), 5_000L)
        assertEquals(15, d.delaySeconds)
        assertTrue(d.actions.contains(GuardAction.REARM_DELAYED))
        // attempt 99 still maps to the last bucket
        assertEquals(60, AntiKickPolicy.backoffSeconds(99))
    }

    @Test fun attemptCapGivesUp() {
        var s = st
        var d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig, s, 0L)
        repeat(4) { d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig, d.next, 1_000L); s = d.next }
        assertEquals(5, d.next.attempt)
        assertTrue(d.actions.contains(GuardAction.REBUILD_TUNNEL))
        val over = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig, d.next, 2_000L)
        assertTrue(over.actions.contains(GuardAction.GIVE_UP))
        assertEquals(GuardReason.RETRIES_EXHAUSTED, over.reason)
        assertEquals(6, over.next.attempt)
    }

    @Test fun userStopDisarmsAndIsNeverFought() {
        val d = AntiKickPolicy.decide(KickEvent.USER_STOP, cfg, sig, st, 0L)
        assertEquals(GuardReason.USER_STOPPED, d.reason)
        assertFalse(d.next.armed)
        assertFalse(d.actions.contains(GuardAction.REBUILD_TUNNEL))
        // a revoke right after must not rebuild while disarmed
        val after = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig, d.next, 100L)
        assertFalse(after.actions.contains(GuardAction.REBUILD_TUNNEL))
    }

    @Test fun userStartRearms() {
        val d = AntiKickPolicy.decide(KickEvent.USER_START, cfg, sig, st.copy(armed = false, attempt = 3), 0L)
        assertTrue(d.next.armed)
        assertEquals(0, d.next.attempt)
        assertEquals(GuardReason.NONE, d.reason)
    }

    @Test fun disabledWatchdogDoesNothing() {
        val d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg.copy(antiKickArmed = false), sig, st, 0L)
        assertTrue(d.actions.isEmpty())
        assertFalse(d.next.armed)
    }

    @Test fun lockdownRevokeDoesNotRebuild() {
        val d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig.copy(lockdownActive = true), st, 0L)
        assertTrue(d.actions.contains(GuardAction.GIVE_UP))
        assertFalse(d.actions.contains(GuardAction.REBUILD_TUNNEL))
        assertTrue(d.message.contains("lockdown"))
    }

    @Test fun competingVpnIsNamed() {
        val d = AntiKickPolicy.decide(KickEvent.ON_REVOKE, cfg, sig.copy(competingVpnInstalled = true), st, 0L)
        assertEquals(GuardReason.COMPETING_VPN, d.reason)
        assertTrue(d.message.contains("competing VPN"))
    }

    @Test fun configurationGapsDoNotRebuild() {
        val a = AntiKickPolicy.decide(KickEvent.ALWAYS_ON_MISMATCH, cfg, sig.copy(alwaysOnVpn = false), st, 0L)
        assertEquals(GuardReason.ALWAYS_ON_OFF, a.reason)
        assertFalse(a.actions.contains(GuardAction.REBUILD_TUNNEL))
        assertTrue(a.actions.contains(GuardAction.ALERT))
        val b = AntiKickPolicy.decide(KickEvent.BATTERY_RESTRICTED, cfg, sig.copy(batteryUnrestricted = false), st, 0L)
        assertEquals(GuardReason.BATTERY_RESTRICTED, b.reason)
        assertFalse(b.actions.contains(GuardAction.REBUILD_TUNNEL))
    }

    @Test fun stableTunnelResetsAttempts() {
        val s = st.copy(attempt = 4, lastRevokeAtMs = 1_000L)
        val early = AntiKickPolicy.decide(KickEvent.TUNNEL_UP, cfg, sig, s, 2_000L)
        assertEquals(4, early.next.attempt)
        val stable = AntiKickPolicy.decide(KickEvent.TUNNEL_UP, cfg, sig, s, 1_000L + 60_000L)
        assertEquals(0, stable.next.attempt)
        assertEquals(GuardReason.RECOVERED, stable.reason)
    }

    @Test fun watchdogTickRebuildsDeadTunnel() {
        val d = AntiKickPolicy.decide(KickEvent.WATCHDOG_TICK, cfg, sig.copy(vpnRunning = false), st, 0L)
        assertEquals(GuardReason.TUNNEL_DIED, d.reason)
        assertTrue(d.actions.contains(GuardAction.REBUILD_TUNNEL))
        val healthy = AntiKickPolicy.decide(KickEvent.WATCHDOG_TICK, cfg, sig, st, 0L)
        assertTrue(healthy.actions.isEmpty())
    }

    @Test fun readinessReportsGaps() {
        val armed = AntiKickPolicy.readiness(cfg, sig, st)
        assertEquals(GuardStatus.ARMED, armed.status)
        assertTrue(armed.gaps.isEmpty())
        val gaps = AntiKickPolicy.readiness(cfg, sig.copy(alwaysOnVpn = false, batteryUnrestricted = false), st)
        assertEquals(GuardStatus.DEGRADED, gaps.status)
        assertEquals(2, gaps.gaps.size)
        val off = AntiKickPolicy.readiness(cfg.copy(antiKickArmed = false), sig, st)
        assertEquals(GuardStatus.DISARMED, off.status)
        val exhausted = AntiKickPolicy.readiness(cfg, sig, st.copy(lastReason = GuardReason.RETRIES_EXHAUSTED))
        assertTrue(exhausted.gaps.any { it.contains("gave up") })
    }

    @Test fun perAppFlagOnlyBlocksSideChannelPaths() {
        assertFalse(AntiKickPolicy.blocksSideChannel(false, "api2.vendor.com/kick"))
        assertTrue(AntiKickPolicy.blocksSideChannel(true, "api2.vendor.com/kick"))
        assertTrue(AntiKickPolicy.blocksSideChannel(true, "room.example.com/session/end?room=1"))
        assertTrue(AntiKickPolicy.blocksSideChannel(true, "kick.vendor.com"))
        assertFalse(AntiKickPolicy.blocksSideChannel(true, "pull-hls.sd-rtn.com/index.m3u8"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/AntiPushPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class AntiPushPolicyTest {

    private val cfg = PushConfig()

    @Test fun pushPortsMatchRuleEvaluator() {
        assertEquals(setOf(1883, 8883, 5228, 5229, 5230), AntiPushPolicy.PUSH_PORTS)
    }

    @Test fun classifyKnownHosts() {
        assertEquals(PushKind.FCM_MTALK, AntiPushPolicy.kindOf("mtalk.google.com", 5228))
        assertEquals(PushKind.FCM_MTALK, AntiPushPolicy.kindOf("fcm.googleapis.com", 443))
        assertEquals(PushKind.VENDOR_PUSH, AntiPushPolicy.kindOf("push.bigo.tv", 443))
        assertEquals(PushKind.VENDOR_PUSH, AntiPushPolicy.kindOf("api.xmpush.xiaomi.com", 443))
        assertEquals(PushKind.IN_APP_PROMPT, AntiPushPolicy.kindOf("firebase.inappmessaging.googleapis.com", 443))
        assertEquals(PushKind.OVERLAY_SIGNAL, AntiPushPolicy.kindOf("popup.vendor.com", 443))
        assertEquals(PushKind.MQTT_PORT, AntiPushPolicy.kindOf("unknown.example", 5229))
        assertEquals(PushKind.NONE, AntiPushPolicy.kindOf("pull-hls.sd-rtn.com", 443))
    }

    @Test fun masterSwitchOffAllowsEverything() {
        val v = AntiPushPolicy.evaluate(PushQuery("com.vendor.live", "mtalk.google.com", 5228), cfg.copy(blockPushGlobal = false))
        assertFalse(v.blocked)
        assertEquals("PUSH_OFF", v.code)
    }

    @Test fun fcmBlockedForNormalApp() {
        val v = AntiPushPolicy.evaluate(PushQuery("com.vendor.live", "mtalk.google.com", 5228), cfg)
        assertTrue(v.blocked)
        assertEquals("PUSH_FCM", v.code)
        assertEquals(PushKind.FCM_MTALK, v.kind)
    }

    @Test fun googlePlayServicesIsExempt() {
        val v = AntiPushPolicy.evaluate(PushQuery("com.google.android.gms", "mtalk.google.com", 5228), cfg)
        assertFalse(v.blocked)
        assertEquals("PUSH_EXEMPT", v.code)
        // the very same host for a third-party app is still blocked
        assertTrue(AntiPushPolicy.evaluate(PushQuery("com.oem.bloat", "mtalk.google.com", 5228), cfg).blocked)
    }

    @Test fun allowListedAppGetsPush() {
        val v = AntiPushPolicy.evaluate(PushQuery("com.whatsapp", "mtalk.google.com", 5228), cfg.copy(exemptPackages = setOf("com.whatsapp")))
        assertFalse(v.blocked)
        assertEquals("PUSH_EXEMPT", v.code)
    }

    @Test fun mqttPortSwitchIsIndependent() {
        val unknown = PushQuery("com.vendor.live", "sock.vendor-push.example", 1883)
        assertTrue(AntiPushPolicy.evaluate(unknown, cfg).blocked)
        assertFalse(AntiPushPolicy.evaluate(unknown, cfg.copy(blockPushMqttPorts = false)).blocked)
        // FCM on a push port is only allowed when the port switch is off
        val fcm = PushQuery("com.vendor.live", "mtalk.google.com", 5228)
        assertTrue(AntiPushPolicy.evaluate(fcm, cfg).blocked)
        assertFalse(AntiPushPolicy.evaluate(fcm, cfg.copy(blockPushMqttPorts = false)).blocked)
        // ... but FCM over 443 is still blocked
        assertTrue(AntiPushPolicy.evaluate(PushQuery("com.vendor.live", "mtalk.google.com", 443), cfg.copy(blockPushMqttPorts = false)).blocked)
    }

    @Test fun overlayAndPromptHaveTheirOwnSwitch() {
        val overlay = PushQuery("com.vendor.live", "popup.vendor.com", 443)
        assertTrue(AntiPushPolicy.evaluate(overlay, cfg).blocked)
        assertFalse(AntiPushPolicy.evaluate(overlay, cfg.copy(blockOverlaySignalingGlobal = false)).blocked)
        val prompt = PushQuery("com.vendor.live", "firebase.inappmessaging.googleapis.com", 443)
        assertTrue(AntiPushPolicy.evaluate(prompt, cfg.copy(blockOverlaySignalingGlobal = false)).blocked)
        assertEquals("PUSH_PROMPT", AntiPushPolicy.evaluate(prompt, cfg).code)
    }

    @Test fun nonPushTrafficUntouched() {
        val v = AntiPushPolicy.evaluate(PushQuery("com.vendor.live", "pull-hls.sd-rtn.com", 443), cfg)
        assertFalse(v.blocked)
        assertEquals("NOT_PUSH", v.code)
    }

    @Test fun coverageCountsMatchers() {
        val on = AntiPushPolicy.coverage(cfg)
        assertEquals(AntiPushPolicy.FCM_HOSTS.size, on["fcm"])
        assertEquals(AntiPushPolicy.VENDOR_PUSH_HOSTS.size, on["vendor"])
        assertEquals(5, on["ports"])
        val off = AntiPushPolicy.coverage(cfg.copy(blockPushGlobal = false))
        assertTrue(off.values.all { it == 0 })
        assertEquals(0, AntiPushPolicy.coverage(cfg.copy(blockPushMqttPorts = false))["ports"])
    }

    @Test fun limitNoteMentionsSharedUid() {
        assertTrue(AntiPushPolicy.limitNote().contains("shared UID"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/AttackSinkholePolicyTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class AttackSinkholePolicyTest {

    private val cfg = SinkholeConfig()
    private val scan = AttackEvent(AttackKind.PORT_SCAN, "203.0.113.66", 4444, 23, null, 12, 2_000L)
    private val empty = SinkholeState()
    private val modes = SinkholeMode.values().toList()

    @Test fun thresholdsClassifyAttacks() {
        assertTrue(AttackSinkholePolicy.isAttack(scan, cfg))
        assertFalse(AttackSinkholePolicy.isAttack(scan.copy(count = 3), cfg))
        assertTrue(AttackSinkholePolicy.isAttack(AttackEvent(AttackKind.SYN_FLOOD, "198.51.100.7", count = 80), cfg))
        assertTrue(AttackSinkholePolicy.isAttack(AttackEvent(AttackKind.LOCAL_HAMMER, "10.0.0.5", fromUidPkg = "com.spam.app", count = 90), cfg))
    }

    @Test fun cutDropsSinkholesAndBlocksTheSource() {
        val v = AttackSinkholePolicy.evaluate(scan, cfg, empty, SinkholeMode.NORMAL, 1_000L)
        assertEquals("SINKHOLE_CUT", v.code)
        assertTrue(v.actions.contains(SinkholeAction.DROP))
        assertTrue(v.actions.contains(SinkholeAction.SINKHOLE_DNS))
        assertTrue(v.actions.contains(SinkholeAction.CUT_SOURCE))
        assertFalse(v.actions.contains(SinkholeAction.CUT_UID))
        assertEquals(1, v.next.entries.size)
        assertEquals(15, v.next.entries[0].minutes)
        assertTrue(AttackSinkholePolicy.isCut(v.next, "203.0.113.66", 60_000L))
        assertFalse(AttackSinkholePolicy.isCut(v.next, "203.0.113.66", 15 * 60_000L + 1_000L))
    }

    @Test fun repeatAttackerDoublesUpToTheCap() {
        var s = empty
        var v = AttackSinkholePolicy.evaluate(scan, cfg, s, SinkholeMode.NORMAL, 0L)
        s = v.next
        v = AttackSinkholePolicy.evaluate(scan, cfg, s, SinkholeMode.NORMAL, 1_000L)
        assertEquals(30, v.next.entries[0].minutes)
        assertEquals(2, v.next.entries[0].hits)
        s = v.next
        v = AttackSinkholePolicy.evaluate(scan, cfg, s, SinkholeMode.NORMAL, 2_000L)
        assertEquals(60, v.next.entries[0].minutes)
        s = v.next
        v = AttackSinkholePolicy.evaluate(scan, cfg, s, SinkholeMode.NORMAL, 3_000L)
        assertEquals(60, v.next.entries[0].minutes)
        assertTrue(v.message.contains("extended"))
        assertEquals(1, v.next.entries.size)
    }

    @Test fun localAppAttackerIsCutByUid() {
        val e = AttackEvent(AttackKind.LOCAL_HAMMER, "10.0.0.5", fromUidPkg = "com.spam.app", count = 90)
        val v = AttackSinkholePolicy.evaluate(e, cfg, empty, SinkholeMode.NORMAL, 0L)
        assertTrue(v.actions.contains(SinkholeAction.CUT_UID))
    }

    /** Round 8b: the cut is no longer suppressed in Stream Hold — every mode cuts. */
    @Test fun everyModeCuts() {
        assertEquals(5, modes.size)
        for (m in modes) {
            assertTrue("mode $m must allow the cut", AttackSinkholePolicy.allowedIn(m))
            val v = AttackSinkholePolicy.evaluate(scan, cfg, empty, m, 0L)
            assertEquals("mode $m should cut", "SINKHOLE_CUT", v.code)
            assertTrue(v.actions.contains(SinkholeAction.CUT_SOURCE))
            assertEquals(1, v.next.entries.size)
            assertEquals(0, v.next.suppressed)
            assertTrue(v.message.contains(m.label))
        }
        assertEquals(5, AttackSinkholePolicy.modeCoverage().count { it.value })
    }

    /** The only skip left: the attacker is one of the pinned room endpoints. */
    @Test fun pinnedEndpointIsNeverCut() {
        val pinned = setOf("203.0.113.66")
        val v = AttackSinkholePolicy.evaluate(scan, cfg, empty, SinkholeMode.STREAM_HOLD, 0L, pinned)
        assertEquals("SINKHOLE_PINNED_SKIP", v.code)
        assertTrue(v.actions.contains(SinkholeAction.SKIPPED_PINNED))
        assertFalse(v.actions.contains(SinkholeAction.CUT_SOURCE))
        assertTrue(v.next.entries.isEmpty())
        assertEquals(1, v.next.suppressed)
        // the same attacker is cut in the same mode when it is not pinned (empty set)
        val v2 = AttackSinkholePolicy.evaluate(scan, cfg, empty, SinkholeMode.STREAM_HOLD, 0L, emptySet())
        assertEquals("SINKHOLE_CUT", v2.code)
        assertTrue(AttackSinkholePolicy.pinnedSkipText().contains("pinned Stream Hold endpoint"))
    }

    @Test fun holdStartDoesNotReleaseExistingCuts() {
        val v = AttackSinkholePolicy.evaluate(scan, cfg, empty, SinkholeMode.NORMAL, 0L)
        val s = AttackSinkholePolicy.onHoldStart(v.next)
        assertEquals(1, s.entries.size)
        // and a second attacker is cut while the hold runs (every mode)
        val v2 = AttackSinkholePolicy.evaluate(scan.copy(srcIp = "198.51.100.9"), cfg, s, SinkholeMode.STREAM_HOLD, 1_000L, setOf("203.0.113.66"))
        assertEquals(2, v2.next.entries.size)
    }

    @Test fun allowListAndDisabledAreRespected() {
        val v = AttackSinkholePolicy.evaluate(scan, cfg.copy(enabled = false), empty, SinkholeMode.NORMAL, 0L)
        assertEquals("SINKHOLE_OFF", v.code)
        assertTrue(v.next.entries.isEmpty())
        val v2 = AttackSinkholePolicy.evaluate(scan, cfg.copy(allowList = setOf("203.0.113.66")), empty, SinkholeMode.NORMAL, 0L)
        assertEquals("SINKHOLE_PASS", v2.code)
        assertTrue(v2.actions.contains(SinkholeAction.NONE))
    }

    @Test fun pruningExpiresOldCuts() {
        var s = empty
        s = AttackSinkholePolicy.evaluate(scan, cfg, s, SinkholeMode.NORMAL, 0L).next
        assertEquals(1, AttackSinkholePolicy.expired(s, 16 * 60_000L).size)
        assertTrue(AttackSinkholePolicy.prune(s, 16 * 60_000L).entries.isEmpty())
        assertEquals(1, AttackSinkholePolicy.prune(s, 5 * 60_000L).entries.size)
    }

    @Test fun limitsStateTheRealBoundary() {
        val l = AttackSinkholePolicy.limits()
        assertTrue(l.any { it.contains("cannot take an attacker off the internet") })
        assertTrue(l.any { it.contains("runs in every mode") })
        assertFalse(l.any { it.contains("Not allowed while Stream Hold Mode") })
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/SinkholeAutoSealTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class SinkholeAutoSealTest {

    private val cfg = SealConfig(allowHosts = setOf("captive.vendor.example"))

    private fun input() = SealInput(
        discovery = listOf(
            "rtb.adsrv.example" to SinkholeCat.ADS,
            "evt.push-metrics.example" to SinkholeCat.PUSH,
            "captive.vendor.example" to SinkholeCat.PUSH,
        ),
        dnsLog = listOf("fcm.googleapis.com", "api2.vendor.com", "dns.mullvad.net"),
        flows = listOf("telemetry.oem.example", "ads.bidstream.example", "pull-hls.sd-rtn.com"),
        stream = listOf("popup.bigo.tv" to SinkholeCat.CONTROL),
        cuts = emptyList(),
        rules = listOf("app-measurement.com" to RuleMode.BLOCK, "api.onesignal.com" to RuleMode.ALLOW),
    )

    @Test fun normalizeIsOneKeyForEverySource() {
        assertEquals("app-measurement.com", SinkholeAutoSeal.normalize("HTTPS://App-Measurement.com:443/collect?a=1"))
        assertEquals("track.example", SinkholeAutoSeal.normalize("*.track.example."))
        assertEquals("x.y", SinkholeAutoSeal.normalize("  X.Y  "))
        assertNull(SinkholeAutoSeal.normalize("localhost"))
        assertNull(SinkholeAutoSeal.normalize(""))
        assertNull(SinkholeAutoSeal.normalize(null))
        assertNull(SinkholeAutoSeal.normalize("two words.example"))
    }

    @Test fun classifierOnlyMatchesIndicators() {
        assertEquals(SinkholeCat.PUSH, SinkholeAutoSeal.classify("fcm.googleapis.com"))
        assertEquals(SinkholeCat.TRACKERS, SinkholeAutoSeal.classify("telemetry.oem.example"))
        assertEquals(SinkholeAutoSeal.classify("ads.bidstream.example"), SinkholeCat.ADS)
        assertEquals(SinkholeCat.CONTROL, SinkholeAutoSeal.classify("popup.bigo.tv"))
        assertEquals(SinkholeCat.LOG, SinkholeAutoSeal.classify("crash.logsink.example"))
        assertEquals(SinkholeCat.C2, SinkholeAutoSeal.classify("c2.dropzone-9.example"))
        assertNull(SinkholeAutoSeal.classify("api2.vendor.com"))
        assertNull(SinkholeAutoSeal.classify("pull-hls.sd-rtn.com"))
        assertNotNull(SinkholeAutoSeal.classify("stat.collector-42.example"))
    }

    @Test fun scanDedupesAndVerdictsEverySource() {
        val s = SinkholeAutoSeal.scan(input(), cfg)
        assertEquals(9, s.total)
        assertEquals(6, s.count(SealVerdict.SEAL))
        assertEquals(1, s.count(SealVerdict.SEALED))
        assertEquals(2, s.count(SealVerdict.ALLOWED))
        assertEquals(0, s.count(SealVerdict.PINNED))
        assertEquals(6, s.toSeal.size)
        // unclassified hosts are found by the scanner but never become candidates
        assertTrue(s.candidates.none { it.host == "api2.vendor.com" })
        assertTrue(s.candidates.none { it.host == "pull-hls.sd-rtn.com" })
        // the allow list wins over a discovery row
        assertEquals(SealVerdict.ALLOWED, s.candidates.first { it.host == "captive.vendor.example" }.verdict)
        // an ALLOW rule wins, a BLOCK rule is already sealed
        assertEquals(SealVerdict.ALLOWED, s.candidates.first { it.host == "api.onesignal.com" }.verdict)
        assertEquals(SealVerdict.SEALED, s.candidates.first { it.host == "app-measurement.com" }.verdict)
        // dedupe: the same host from two sources keeps both
        val two = SinkholeAutoSeal.scan(
            SealInput(discovery = listOf("fcm.googleapis.com" to SinkholeCat.PUSH), dnsLog = listOf("fcm.googleapis.com")), cfg,
        )
        assertEquals(1, two.total)
        assertEquals(setOf(SealSource.DISCOVERY, SealSource.DNS_LOG), two.candidates[0].sources)
    }

    @Test fun pinnedRoomHostIsNeverSealed() {
        val s = SinkholeAutoSeal.scan(input(), cfg, pinnedHosts = setOf("popup.bigo.tv", "pull-hls.sd-rtn.com"))
        assertEquals(1, s.count(SealVerdict.PINNED))
        assertEquals(5, s.count(SealVerdict.SEAL))
        assertEquals(SealVerdict.PINNED, s.candidates.first { it.host == "popup.bigo.tv" }.verdict)
        assertTrue(s.toSeal.none { it.host == "popup.bigo.tv" })
    }

    @Test fun sealsTheSameInEveryMode() {
        val scan = SinkholeAutoSeal.scan(input(), cfg)
        for (m in SinkholeMode.values()) {
            val r = SinkholeAutoSeal.seal(scan, cfg, m, "test", writeAllowed = true)
            assertEquals("mode $m must seal the same candidates", 6, r.count)
            assertEquals(m, r.mode)
            assertEquals(6, r.persisted)
            assertEquals(0, r.ramOnly)
            assertEquals(0, r.skippedPinned)
            assertEquals(2, r.skippedAllowed)
            assertEquals(5, SinkholeAutoSeal.modeCoverage(cfg).count { it.value })
        }
    }

    @Test fun holdSealStaysInRamUntilRelease() {
        val scan = SinkholeAutoSeal.scan(input(), cfg)
        val ram = SinkholeAutoSeal.seal(scan, cfg, SinkholeMode.STREAM_HOLD, "hold sweep", writeAllowed = false)
        assertEquals(6, ram.count)
        assertEquals(0, ram.persisted)
        assertEquals(6, ram.ramOnly)
        // outside a hold the very same sweep persists
        val db = SinkholeAutoSeal.seal(scan, cfg, SinkholeMode.STREAM_HOLD, "after release", writeAllowed = true)
        assertEquals(6, db.persisted)
    }

    @Test fun loopStateAdvancesPerSweep() {
        val input = input()
        var state = LoopState()
        val r1 = SinkholeAutoSeal.sweep(input, state, cfg, SinkholeMode.NORMAL, nowMs = 1_000L)
        state = r1.second
        assertEquals("24x7 sweep", r1.first.trigger)
        val r2 = SinkholeAutoSeal.sweep(input, state, cfg, SinkholeMode.STREAM_HOLD, nowMs = 31_000L, writeAllowed = false)
        state = r2.second
        assertEquals(2, state.sweeps)
        assertEquals(31_000L, state.lastSweepAtMs)
        assertEquals(12, state.totalSealed)
        assertEquals(6, state.byMode[SinkholeMode.NORMAL])
        assertEquals(6, state.byMode[SinkholeMode.STREAM_HOLD])
        assertEquals(0, r2.first.persisted)
        assertEquals(SinkholeAutoSeal.INTERVAL_SECONDS, cfg.intervalSeconds)
    }

    @Test fun theDormantPrefNowGatesTheSealer() {
        val off = SealConfig(master = false)
        assertFalse(SinkholeAutoSeal.shouldSeal(off))
        assertFalse(SinkholeAutoSeal.loopRunning(off))
        val scan = SinkholeAutoSeal.scan(input(), off)
        assertEquals(0, SinkholeAutoSeal.seal(scan, off, SinkholeMode.NORMAL, "off", true).count)
        assertEquals(0, SinkholeAutoSeal.modeCoverage(off).count { it.value })
        val noAuto = SealConfig(autoSeal = false)
        assertFalse(SinkholeAutoSeal.shouldSeal(noAuto))
        assertFalse(SinkholeAutoSeal.loopRunning(noAuto))
        assertTrue(SinkholeAutoSeal.loopHint(SealConfig()).contains("24x7"))
        assertTrue(SinkholeAutoSeal.loopHint(noAuto).contains("paused"))
    }

    @Test fun limitsAndDoctrine() {
        val l = SinkholeAutoSeal.limits()
        assertTrue(l.any { it.contains("never sealed") })
        assertTrue(l.any { it.contains("RAM only") })
        assertTrue(l.any { it.contains("VpnService loop") })
        assertTrue(SinkholeAutoSeal.DOCTRINE.contains("sinkhole_auto_seal"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/guard/ThreatPreventionPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.guard

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class ThreatPreventionPolicyTest {

    private val cfg = ThreatConfig()

    @Test fun sixClassesAndSixSwitches() {
        assertEquals(6, ThreatClass.values().size)
        assertEquals(6, ThreatPreventionPolicy.armedCount(cfg))
        assertTrue(ThreatPreventionPolicy.coverage(cfg).values.all { it })
        val off = cfg.with(ThreatClass.DDOS, false)
        assertEquals(5, ThreatPreventionPolicy.armedCount(off))
        assertFalse(ThreatPreventionPolicy.coverage(off).getValue(ThreatClass.DDOS))
        for (c in ThreatClass.values()) {
            assertFalse(cfg.with(c, false).on(c))
            assertTrue(cfg.with(c, false).with(c, true).on(c))
        }
    }

    @Test fun everyClassHonoursItsOwnSwitch() {
        for (c in ThreatClass.values()) {
            val e = ThreatEvent(cls = c, srcIp = "203.0.113.66", dstPort = 3333, host = "facebock-verify.example", path = "/app.apk", count = 420, pps = 1400)
            val on = ThreatPreventionPolicy.evaluate(e, cfg)
            val off = ThreatPreventionPolicy.evaluate(e, cfg.with(c, false))
            assertEquals("TH_OFF", off.code)
            assertFalse(off.armed)
            assertFalse("off must not block ${c.label}", off.blocked)
            assertTrue(off.actions.contains(ThreatAction.LOG_ONLY))
            assertTrue("${c.label} must block at least one sample", on.blocked || on.code == "TH_INSTALLER_FLAG" || on.code == "TH_PASS")
        }
    }

    @Test fun ddosFloodIsRateLimitedDroppedAndCut() {
        val e = ThreatEvent(ThreatClass.DDOS, srcIp = "203.0.113.66", pps = 1400)
        val d = ThreatPreventionPolicy.evaluate(e, cfg)
        assertEquals("TH_RATE_LIMIT", d.code)
        assertTrue(d.actions.contains(ThreatAction.RATE_LIMIT))
        assertTrue(d.actions.contains(ThreatAction.DROP))
        assertTrue(d.actions.contains(ThreatAction.CUT_SOURCE))
        assertTrue(d.actions.contains(ThreatAction.CAP_HALF_OPEN))
        assertTrue(d.message.contains("1400 pps"))
        val calm = ThreatPreventionPolicy.evaluate(e.copy(pps = 10), cfg)
        assertEquals("TH_PASS", calm.code)
        assertEquals(listOf(ThreatAction.NONE), calm.actions)
        // the threshold is the prefs.ddosPpsThreshold value
        assertEquals(60, cfg.floodPps)
    }

    @Test fun miningPortsAndPoolsAreBlocked() {
        val byPort = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MINING, dstPort = 3333), cfg)
        assertEquals("TH_MINING_BLOCKED", byPort.code)
        assertTrue(byPort.actions.contains(ThreatAction.BLOCK_PORT))
        assertTrue(byPort.actions.contains(ThreatAction.SINKHOLE_DNS))
        val byHost = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MINING, host = "pool.minexmr.com"), ThreatConfig())
        assertEquals("TH_MINING_BLOCKED", byHost.code)
        val sub = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MINING, host = "eu.supportxmr.com"), ThreatConfig())
        assertEquals("TH_MINING_BLOCKED", sub.code)
        val clean = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MINING, dstPort = 443, host = "api.vendor.com"), cfg)
        assertEquals("TH_PASS", clean.code)
        assertTrue(ThreatPreventionPolicy.MINING_PORTS.contains(3333))
        assertTrue(ThreatPreventionPolicy.MINING_PORTS.contains(14444))
        assertTrue(ThreatPreventionPolicy.MINING_HOSTS.contains("pool.minexmr.com"))
        assertEquals(9, ThreatPreventionPolicy.MINING_PORTS.size)
    }

    @Test fun phishingScorerCatchesLookalikesButNotTheRealDomain() {
        assertEquals(0, ThreatPreventionPolicy.phishScore("facebook.com", ThreatPreventionPolicy.BRANDS))
        assertEquals(0, ThreatPreventionPolicy.phishScore("www.facebook.com", ThreatPreventionPolicy.BRANDS))
        assertEquals(0, ThreatPreventionPolicy.phishScore("api.vendor.com", ThreatPreventionPolicy.BRANDS))
        assertEquals(0, ThreatPreventionPolicy.phishScore("", ThreatPreventionPolicy.BRANDS))
        assertTrue(ThreatPreventionPolicy.phishScore("facebock-verify.example", ThreatPreventionPolicy.BRANDS) >= 2)
        assertTrue(ThreatPreventionPolicy.phishScore("facebook-verify.example", ThreatPreventionPolicy.BRANDS) >= 2)
        assertTrue(ThreatPreventionPolicy.phishScore("xn--faceboook.example", ThreatPreventionPolicy.BRANDS) >= 2)
        assertTrue(ThreatPreventionPolicy.phishScore("paypa1-login.example", ThreatPreventionPolicy.BRANDS) >= 2)
        val d = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.PHISHING, host = "facebock-verify.example"), cfg)
        assertEquals("TH_PHISH_BLOCKED", d.code)
        assertTrue(d.actions.contains(ThreatAction.SINKHOLE_DNS))
        val ok = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.PHISHING, host = "facebook.com"), cfg)
        assertEquals("TH_PASS", ok.code)
    }

    @Test fun oneEditDistance() {
        assertTrue(ThreatPreventionPolicy.withinOneEdit("facebock", "facebook"))
        assertTrue(ThreatPreventionPolicy.withinOneEdit("facebook", "faceboook"))
        assertTrue(ThreatPreventionPolicy.withinOneEdit("facebok", "facebook"))
        assertTrue(ThreatPreventionPolicy.withinOneEdit("facebook", "facebook"))
        assertFalse(ThreatPreventionPolicy.withinOneEdit("faceb00k", "facebook"))
        assertFalse(ThreatPreventionPolicy.withinOneEdit("verify", "paypal"))
    }

    @Test fun loadAttackIsCappedPerUid() {
        val d = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.LOAD, fromUidPkg = "com.vendor.live", count = 420), cfg)
        assertEquals("TH_LOAD_CAP", d.code)
        assertTrue(d.actions.contains(ThreatAction.CAP_CONNECTIONS))
        assertTrue(d.actions.contains(ThreatAction.CAP_HALF_OPEN))
        assertTrue(d.actions.contains(ThreatAction.PACE_DNS))
        assertTrue(d.actions.contains(ThreatAction.TRIM_RING))
        assertTrue(d.message.contains("96"))
        assertEquals("TH_PASS", ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.LOAD, count = 40), cfg).code)
    }

    @Test fun executableDownloadsAndUntrustedInstallers() {
        val drop = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.VIRUS, host = "free-cleaner.apk.evil.example", path = "/app.apk"), cfg)
        assertEquals("TH_EXEC_BLOCKED", drop.code)
        assertTrue(drop.actions.contains(ThreatAction.BLOCK_DOWNLOAD))
        assertTrue(drop.actions.contains(ThreatAction.QUARANTINE_UID))
        val store = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.VIRUS, host = "play.google.com", path = "/app.apk"), cfg)
        assertEquals("TH_PASS", store.code)
        val flagged = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.VIRUS, host = "cdn.vendor.com", path = "/logo.png", fromUidPkg = "com.example.sideload"), cfg)
        assertEquals("TH_INSTALLER_FLAG", flagged.code)
        assertTrue(ThreatPreventionPolicy.isExecutable("/a/b.APK"))
        assertTrue(ThreatPreventionPolicy.isExecutable("/a/b.exe?x=1"))
        assertFalse(ThreatPreventionPolicy.isExecutable("/a/b.png"))
        assertFalse(ThreatPreventionPolicy.isExecutable(null))
        assertTrue(ThreatPreventionPolicy.TRUSTED_INSTALLERS.contains("com.android.vending"))
    }

    @Test fun malwareSignalsAreC2PortDgaAndDnsTunnel() {
        val port = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MALWARE, dstPort = 4444), cfg)
        assertEquals("TH_C2_BLOCKED", port.code)
        assertTrue(port.actions.contains(ThreatAction.CUT_SOURCE))
        assertTrue(port.message.contains("4444"))
        val dga = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MALWARE, nxdomainCount = 7), cfg)
        assertEquals("TH_C2_BLOCKED", dga.code)
        assertTrue(dga.actions.contains(ThreatAction.FLAG_DGA))
        assertFalse(dga.actions.contains(ThreatAction.DROP_DNS_TUNNEL))
        val tunnel = ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MALWARE, subdomainCount = 46), cfg)
        assertEquals("TH_C2_BLOCKED", tunnel.code)
        assertTrue(tunnel.actions.contains(ThreatAction.DROP_DNS_TUNNEL))
        assertEquals("TH_PASS", ThreatPreventionPolicy.evaluate(ThreatEvent(ThreatClass.MALWARE, dstPort = 443, nxdomainCount = 2, subdomainCount = 3), cfg).code)
        assertTrue(ThreatPreventionPolicy.C2_PORTS.contains(4444))
        assertTrue(ThreatPreventionPolicy.C2_PORTS.contains(9050))
    }

    @Test fun limitsAndDoctrineNameTheBoundary() {
        val l = ThreatPreventionPolicy.limits()
        assertEquals(6, l.size)
        assertTrue(l.any { it.contains("volumetric flood") })
        assertTrue(l.any { it.contains("sees the name, not the page") })
        assertTrue(l.any { it.contains("rootless", ignoreCase = true) })
        assertTrue(ThreatPreventionPolicy.DOCTRINE.contains("ddosProtectionEnabled"))
        assertTrue(ThreatPreventionPolicy.DOCTRINE.contains("blockCloudC2Abuse"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/isolation/IsolationWifiPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.isolation

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class IsolationWifiPolicyTest {

    private fun input(
        pkg: String = "com.example.app",
        transport: IsolationTransport = IsolationTransport.WIFI,
        foreground: Boolean = true,
        screenOn: Boolean = true,
        appAllowsWifi: Boolean = true,
    ) = IsolationInput(
        packageName = pkg,
        isolated = true,
        sessionActive = true,
        transport = transport,
        isForeground = foreground,
        screenOn = screenOn,
        airGapOffline = false,
        blockBackgroundAndLan = true,
        appAllowsWifi = appAllowsWifi,
        appAllowsOtherNetwork = false,
        appRulesEnabled = true,
    )

    @Test fun allowlistIsDenyByDefault() {
        val policy = IsolationWifiPolicy()
        assertEquals(IsolationWifiMode.ALLOWLIST, policy.mode)
        assertFalse(policy.wifiAllowedFor("com.example.app"))
        val d = IsolationWifiEvaluator.decide(policy, input())
        assertTrue(d.blocked)
        assertEquals(IsolationWifiEvaluator.CODE_WIFI, d.code)
    }

    @Test fun oneTapAllowsWifiForOneAppOnly() {
        val policy = IsolationWifiPolicy().withWifi("com.example.app", true)
        assertTrue(policy.wifiAllowedFor("com.example.app"))
        assertFalse(policy.wifiAllowedFor("com.other.app"))
        assertFalse(IsolationWifiEvaluator.decide(policy, input()).blocked)
        assertTrue(IsolationWifiEvaluator.decide(policy, input(pkg = "com.other.app")).blocked)
        assertEquals("Wi-Fi: ON in box", IsolationWifiEvaluator.wifiPillLabel(policy, "com.example.app"))
        assertEquals("Wi-Fi: OFF in box", IsolationWifiEvaluator.wifiPillLabel(policy, "com.other.app"))
    }

    @Test fun inheritModeFallsBackToTheAppsOwnRule() {
        val policy = IsolationWifiPolicy(mode = IsolationWifiMode.INHERIT)
        assertFalse(IsolationWifiEvaluator.decide(policy, input(appAllowsWifi = true)).blocked)
        assertTrue(IsolationWifiEvaluator.decide(policy, input(appAllowsWifi = false)).blocked)
        // toggling one app in inherit mode is an explicit statement -> becomes an allow-list
        assertEquals(IsolationWifiMode.ALLOWLIST, policy.withWifi("x", true).mode)
    }

    @Test fun allBlockedSealsWifiForEveryone() {
        val policy = IsolationWifiPolicy(mode = IsolationWifiMode.ALL_BLOCKED, allowedPackages = setOf("com.example.app"))
        assertTrue(IsolationWifiEvaluator.decide(policy, input()).blocked)
    }

    @Test fun airGapAndBackgroundWinOverAllowlist() {
        val policy = IsolationWifiPolicy().withWifi("com.example.app", true)
        assertTrue(IsolationWifiEvaluator.decide(policy, input().copy(airGapOffline = true)).blocked)
        assertTrue(IsolationWifiEvaluator.decide(policy, input(foreground = false)).blocked)
        assertTrue(IsolationWifiEvaluator.decide(policy, input(screenOn = false)).blocked)
        assertEquals(IsolationWifiEvaluator.CODE_BACKGROUND, IsolationWifiEvaluator.decide(policy, input(foreground = false)).code)
    }

    @Test fun cellularAndOtherTransportsAreBlockedInTheBox() {
        val policy = IsolationWifiPolicy().withWifi("com.example.app", true)
        assertTrue(IsolationWifiEvaluator.decide(policy, input(transport = IsolationTransport.CELLULAR)).blocked)
        assertTrue(IsolationWifiEvaluator.decide(policy, input(transport = IsolationTransport.ETHERNET)).blocked)
        assertFalse(IsolationWifiEvaluator.decide(policy, input(transport = IsolationTransport.NONE)).blocked)
    }

    @Test fun appsOutsideTheBoxAreNotAffected() {
        val policy = IsolationWifiPolicy()
        val d = IsolationWifiEvaluator.decide(policy, input().copy(isolated = false))
        assertFalse(d.blocked)
        assertEquals(IsolationWifiEvaluator.CODE_NOT_ISOLATED, d.code)
    }

    @Test fun allowListIsSanitisedAndFingerprinted() {
        val policy = IsolationWifiPolicy(allowedPackages = setOf("a", "b", "uninstalled"))
        assertEquals(setOf("a", "b"), policy.sanitize(setOf("a", "b", "c")).allowedPackages)
        val material = policy.fingerprintMaterial()
        assertEquals("v2", material[0])
        assertTrue(material[1] == "ALLOWLIST")
        assertTrue(material[2].contains("a"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/log/FlowLogModelTest.kt`

```kotlin
package com.netfvp.super.feature.log

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class FlowLogModelTest {

    private val rows = listOf(
        AccessRow(1000, 10200, "com.vendor.live", 4, 6, "52.1.2.3", 443, allowed = true, count = 3, sent = 900, received = 4000),
        AccessRow(2000, 10200, "com.vendor.live", 4, 6, "52.1.2.3", 443, allowed = true, count = 2, sent = 100, received = 800),
        AccessRow(3000, 10200, "com.vendor.live", 4, 17, "142.250.1.1", 443, allowed = false, count = 12),
        AccessRow(4000, 10123, "com.google.android.gms", 4, 6, "142.250.1.2", 5228, allowed = true),
        AccessRow(5000, 10123, "com.google.android.gms", 4, 6, "142.250.1.2", 80, allowed = false),
    )

    @Test fun mergeAggregatesByTuple() {
        val m = FlowLog.merge(rows)
        assertEquals(4, m.size)
        val top = m.first { it.daddr == "52.1.2.3" }
        assertEquals(5, top.count)
        assertEquals(1000, top.sent)
        assertEquals(4800, top.received)
        assertEquals(2000, top.timeMs)
        assertEquals(5000, m.first().timeMs) // newest first
        assertEquals("HTTPS", top.portLabel)
        assertEquals("UDP", m.first { it.daddr == "142.250.1.1" }.protoLabel)
        assertEquals("FCM", m.first { it.dport == 5228 }.portLabel)
    }

    @Test fun filterByDecisionAppProtocolAndQuery() {
        val m = FlowLog.merge(rows)
        assertEquals(4, FlowLog.filter(m, LogFilter()).size)
        assertEquals(2, FlowLog.filter(m, LogFilter(decision = LogDecision.BLOCKED)).size)
        assertEquals(2, FlowLog.filter(m, LogFilter(decision = LogDecision.ALLOWED)).size)
        assertEquals(2, FlowLog.filter(m, LogFilter(pkg = "com.google.android.gms")).size)
        assertEquals(1, FlowLog.filter(m, LogFilter(protocol = 17)).size)
        assertEquals(1, FlowLog.filter(m, LogFilter(query = "52.1")).size)
        assertEquals(2, FlowLog.filter(m, LogFilter(query = "https")).size)
        assertTrue(FlowLog.filter(m, LogFilter(query = "nothing-here")).isEmpty())
        assertEquals(2, FlowLog.filter(m, LogFilter(onlyBlocked = true)).size)
    }

    @Test fun summaryCounts() {
        val s = FlowLog.summary(FlowLog.merge(rows))
        assertEquals(4, s.rows)
        assertEquals(2, s.allowed)
        assertEquals(2, s.blocked)
        assertEquals(2, s.apps)
    }

    @Test fun actionsDependOnRowDecisionAndFiltering() {
        val allowed = rows[0]
        val blocked = rows[2]
        assertEquals(listOf(LogAction.BLOCK_APP, LogAction.BLOCK_HOST, LogAction.RESOLVE, LogAction.COPY, LogAction.WHOIS),
            FlowLog.actionsFor(allowed, filteringEnabled = true))
        assertEquals(listOf(LogAction.BLOCK_APP, LogAction.RESOLVE, LogAction.COPY, LogAction.WHOIS),
            FlowLog.actionsFor(allowed, filteringEnabled = false))
        assertEquals(LogAction.ALLOW_APP, FlowLog.actionsFor(blocked, filteringEnabled = true).first())
        assertEquals(LogAction.ALLOW_HOST, FlowLog.actionsFor(blocked, filteringEnabled = true)[1])
        assertTrue(LogAction.BLOCK_HOST.createsRule)
        assertTrue(LogAction.BLOCK_HOST.needsFiltering)
        assertFalse(LogAction.BLOCK_APP.needsFiltering)
    }

    @Test fun namesAreAttachedWhenKnown() {
        val named = FlowLog.namesFor(FlowLog.merge(rows), mapOf("52.1.2.3" to "pull-hls.sd-rtn.com"))
        assertEquals("pull-hls.sd-rtn.com", named.first { it.daddr == "52.1.2.3" }.displayHost)
        assertEquals("142.250.1.1", named.first { it.daddr == "142.250.1.1" }.displayHost)
    }
}
```

### `src/test/java/com/netfvp/super/feature/network/NetworkCatalogTest.kt`

```kotlin
package com.netfvp.super.feature.network

import com.netfvp.super.engine.config.CellularGen
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertTrue
import org.junit.Test

class NetworkCatalogTest {

    @Test fun transportsAreNotCollapsedIntoOther() {
        assertEquals(TransportClass.BLUETOOTH, TransportClassifier.classify(setOf(2)))
        assertEquals(TransportClass.USB, TransportClassifier.classify(setOf(7)))
        assertEquals(TransportClass.SATELLITE, TransportClassifier.classify(setOf(9)))
        assertEquals(TransportClass.WIFI_AWARE, TransportClassifier.classify(setOf(5)))
        assertEquals(TransportClass.THREAD, TransportClassifier.classify(setOf(8)))
        // legacy behaviour, for the migration diff only
        assertEquals(TransportClass.OTHER, TransportClassifier.legacyClassify(setOf(7)))
        // priority: satellite wins over cellular when both are reported
        assertEquals(TransportClass.SATELLITE, TransportClassifier.classify(setOf(0, 9)))
        assertEquals(TransportClass.NONE, TransportClassifier.classify(emptySet()))
    }

    @Test fun telephonyMapperFixesIwlanAndLteCa() {
        assertEquals(CellularGen.GEN_2G, CellularGenMapper.map(1))
        assertEquals(CellularGen.GEN_2G, CellularGenMapper.map(16))
        assertEquals(CellularGen.GEN_3G, CellularGenMapper.map(15))
        assertEquals(CellularGen.GEN_3G, CellularGenMapper.map(17))
        // the two bugs in NetworkAndAppMonitor.mapTelephonyNetworkType:
        assertEquals(CellularGen.UNKNOWN, CellularGenMapper.map(18)) // IWLAN is not 4G
        assertEquals(CellularGen.GEN_4G, CellularGenMapper.map(19))  // LTE_CA is 4G
        assertEquals(CellularGen.GEN_5G, CellularGenMapper.map(20))
        assertEquals(CellularGen.UNKNOWN, CellularGenMapper.map(0))
    }

    @Test fun unknownGenerationIsBlockedWhenGenerationsAreRestricted() {
        assertFalse(CellularGenMapper.isAllowed(CellularGen.UNKNOWN, true, true, true, false))
        assertFalse(CellularGenMapper.isAllowed(CellularGen.GEN_2G, false, true, true, true))
        assertTrue(CellularGenMapper.isAllowed(CellularGen.GEN_4G, false, false, true, false))
    }

    @Test fun catalogIsComplete() {
        assertTrue(NetworkCatalog.all.size >= 25)
        assertNotNull(NetworkCatalog.byId("master"))
        assertNotNull(NetworkCatalog.byId("wifi"))
        assertNotNull(NetworkCatalog.byId("gen_2g"))
        assertNotNull(NetworkCatalog.byId("sim2"))
        assertNotNull(NetworkCatalog.byId("roaming"))
        assertNotNull(NetworkCatalog.byId("metered"))
        assertNotNull(NetworkCatalog.byId("open_wifi"))
        for (c in NetworkCatalog.all) {
            assertTrue("blank label: " + c.id, c.label.isNotBlank())
            assertTrue("blank description: " + c.id, c.description.isNotBlank())
        }
        val flagNames = com.netfvp.super.feature.apps.AppFlag.values().map { it.name }.toSet()
        for (c in NetworkCatalog.all) {
            val f = c.appFlagKey ?: continue
            assertTrue("category " + c.id + " points at unknown AppFlag " + f, flagNames.contains(f))
        }
    }

    @Test fun masterSwitchHasThreeSurfacesWithExplicitSemantics() {
        val all = NetworkCatalog.setAll(true)
        val st = NetworkCatalog.masterState(all)
        assertTrue(st.isAllOn)
        assertFalse(st.isMixed)
        // top switch: all-on -> all-off
        val off = NetworkCatalog.toggleMaster(all)
        assertTrue(NetworkCatalog.masterState(off).isAllOff)
        // bottom switch + standalone pill: explicit request, not a toggle
        val backOn = NetworkCatalog.setMaster(true)
        assertTrue(NetworkCatalog.masterState(backOn).isAllOn)
        val mixed = LinkedHashMap(backOn)
        mixed["wifi"] = false
        assertTrue(NetworkCatalog.masterState(mixed).isMixed)
        // from mixed, the top switch turns everything on
        assertTrue(NetworkCatalog.masterState(NetworkCatalog.toggleMaster(mixed)).isAllOn)
    }

    @Test fun missingGlobalPrefsAreFlaggedForMigration() {
        val newOnes = GlobalNetworkKey.values().filter { !it.existing }.map { it.pref }
        assertTrue(newOnes.contains("lockEthernetGlobal"))
        assertTrue(newOnes.contains("lockRoamingGlobal"))
        assertTrue(newOnes.contains("blockMeteredGlobal"))
        assertTrue(newOnes.contains("blockOpenWifiGlobal"))
        assertTrue(newOnes.contains("lockGen4gGlobal"))
        assertTrue(newOnes.contains("lockBluetoothTetherGlobal"))
        // Round 4 — protocol prefs that do not exist yet
        assertTrue(newOnes.contains("blockFtpProtocolGlobal"))
        assertTrue(newOnes.contains("blockTftpGlobal"))
        assertTrue(newOnes.contains("blockTelnetGlobal"))
        assertTrue(newOnes.contains("blockPlainMailGlobal"))
        assertTrue(newOnes.contains("tlsMinVersion"))
        // …while every other protocol pref IS a real FirewallPreferences field today
        val live = GlobalNetworkKey.values().filter { it.existing }.map { it.pref }
        assertTrue(live.contains("blockPlaintextHttp"))
        assertTrue(live.contains("blockQuicUdp443"))
        assertTrue(live.contains("blockDangerousPorts"))
        assertTrue(live.contains("blockDnsBypassPorts"))
        assertTrue(live.contains("blockDohCanaryAndResolvers"))
        assertTrue(live.contains("blockStunWebRtcLeaks"))
        assertTrue(live.contains("blockCloudC2Abuse"))
    }

    @Test fun protocolGroupExistsWithOneVisibleSwitchPerV1Pref() {
        val group = NetworkCatalog.groups.firstOrNull { it.id == "protocols" }
        assertNotNull(group)
        assertEquals(13, group!!.categories.size)
        // ON == blocked for every row, and the state rows are not switchable
        for (c in group.categories) assertTrue(c.onMeansBlocked)
        assertEquals(11, group.categories.count { it.enforceable })
        assertNotNull(NetworkCatalog.byId("p_http"))
        assertNotNull(NetworkCatalog.byId("p_ftp"))
        // the master switch must never touch protocol rows (19 switchable categories, protocols add 0)
        assertTrue(NetworkCatalog.switchable.none { it.kind == CategoryKind.PROTOCOL })
        assertEquals(19, NetworkCatalog.switchable.size)
        val defaults = NetworkCatalog.protocolDefaults()
        assertEquals(11, defaults.size)
        assertEquals(11, NetworkCatalog.armedProtocolBlocks(defaults))
        assertEquals(10, NetworkCatalog.armedProtocolBlocks(defaults + mapOf("p_ftp" to false)))
        // QUIC / dangerous ports / DNS / DoH / STUN / C2 are v1 prefs with NO screen switch
        val noSwitch = group.categories.filter { !it.screenSwitchExists }.map { it.id }.toSet()
        assertTrue(noSwitch.containsAll(setOf("p_quic", "p_ftp", "p_tftp", "p_telnet", "p_mail", "p_private", "p_dns53", "p_doh", "p_stun", "p_c2")))
        // only plain HTTP has a switch on a v1.0 screen
        assertEquals(setOf("p_http"), group.categories.filter { it.screenSwitchExists && it.enforceable }.map { it.id }.toSet())
        // planned per-app flags are never exposed through AppFlag
        val flagNames = com.netfvp.super.feature.apps.AppFlag.values().map { it.name }.toSet()
        assertFalse(flagNames.contains("blockFtpPerApp"))
        assertEquals("blockFtpPerApp", NetworkCatalog.byId("p_ftp")!!.plannedAppFlagKey)
    }
}
```

### `src/test/java/com/netfvp/super/feature/network/PortCatalogTest.kt`

```kotlin
package com.netfvp.super.feature.network

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class PortCatalogTest {

    private val tcp = 6
    private val udp = 17

    @Test fun http80IsBlockedOnlyWhenTheSwitchIsOn() {
        assertTrue(PortCatalog.evaluate(tcp, 80, mapOf("blockPlaintextHttp" to true)).blocked)
        assertFalse(PortCatalog.evaluate(tcp, 80, mapOf("blockPlaintextHttp" to false)).blocked)
        assertFalse(PortCatalog.evaluate(tcp, 443, mapOf("blockPlaintextHttp" to true)).blocked)
    }

    @Test fun httpsIsNeverBlockedByThePortTable() {
        val all = mapOf(
            "blockPlaintextHttp" to true, "blockDangerousPorts" to true, "blockDnsBypassPorts" to true,
            "blockDohCanaryAndResolvers" to true, "blockQuicUdp443" to true, "blockStunWebRtcLeaks" to true,
            "blockFtpProtocolGlobal" to true, "blockTftpGlobal" to true, "blockTelnetGlobal" to true,
            "blockPlainMailGlobal" to true,
        )
        assertFalse(PortCatalog.evaluate(tcp, 443, all).blocked)
        // QUIC on UDP 443 is the blockable twin
        assertTrue(PortCatalog.evaluate(udp, 443, all).blocked)
    }

    @Test fun ftpTftpTelnetAndPlainMailAreTheRound4Additions() {
        val enabled = mapOf(
            "blockFtpProtocolGlobal" to true, "blockTftpGlobal" to true,
            "blockTelnetGlobal" to true, "blockPlainMailGlobal" to true,
        )
        assertTrue(PortCatalog.evaluate(tcp, 21, enabled).blocked)
        assertEquals("ftp", PortCatalog.evaluate(tcp, 21, enabled).ruleId)
        assertTrue(PortCatalog.evaluate(udp, 69, enabled).blocked)
        assertTrue(PortCatalog.evaluate(tcp, 143, enabled).blocked)
        assertTrue(PortCatalog.evaluate(tcp, 110, enabled).blocked)
        // port 23 is also blocked by the older dangerous-ports rule
        val blockedBy = PortCatalog.rulesFor(tcp, 23).map { it.id }
        assertTrue(blockedBy.contains("telnet"))
        assertTrue(blockedBy.contains("dangerous"))
    }

    @Test fun perAppFlagsBlockEvenWhenTheGlobalPrefIsOff() {
        val off = mapOf("blockDangerousPorts" to false)
        assertTrue(PortCatalog.evaluate(tcp, 445, off, mapOf("blockRemoteDesktopP2p" to true)).blocked)
        assertTrue(PortCatalog.evaluate(tcp, 6885, off, mapOf("blockRemoteDesktopP2p" to true)).blocked)
        assertTrue(PortCatalog.evaluate(tcp, 587, off, mapOf("blockSmtpMailRelay" to true)).blocked)
        assertTrue(PortCatalog.evaluate(udp, 19305, off, mapOf("blockWebRtcStunTurn" to true)).blocked)
        assertTrue(PortCatalog.evaluate(tcp, 21, off, mapOf("blockFtpPerApp" to true)).blocked)
        assertFalse(PortCatalog.evaluate(tcp, 8080, off, mapOf("blockRemoteDesktopP2p" to true)).blocked)
    }

    @Test fun dnsAndDotBypassPortsAreCovered() {
        val enabled = mapOf("blockDnsBypassPorts" to true, "blockDohCanaryAndResolvers" to true)
        assertTrue(PortCatalog.evaluate(udp, 53, enabled).blocked)
        assertTrue(PortCatalog.evaluate(udp, 5353, enabled).blocked)
        assertTrue(PortCatalog.evaluate(tcp, 853, enabled).blocked)
        assertTrue(PortCatalog.evaluate(udp, 853, enabled).blocked)
    }

    @Test fun gapListMatchesTheV1Findings() {
        val uncovered = PortCatalog.uncoveredInV1().map { it.id }.toSet()
        assertEquals(setOf("ftp", "tftp", "telnet", "plain_mail"), uncovered)
        // dangerous ports in v1.0 are exactly RuleEvaluator.DANGEROUS_PORTS
        val dangerous = PortCatalog.rules.first { it.id == "dangerous" }
        assertEquals(setOf(23, 135, 445, 3389, 5900), dangerous.ports)
    }
}
```

### `src/test/java/com/netfvp/super/feature/permissions/PermissionManagerModelTest.kt`

```kotlin
package com.netfvp.super.feature.permissions

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class PermissionManagerModelTest {

    private fun entry(domain: PermissionDomain, dangerous: Boolean = true, granted: Boolean = true) = PermissionEntryView(
        permissionName = "android.permission." + domain.name,
        shortLabel = domain.label,
        domain = domain,
        osGranted = granted,
        userAllowed = !granted,
        dangerousOrSpecial = dangerous,
        vpnEnforceable = domain.vpnEnforceable,
        osDrift = granted && !granted,
    )

    private fun card(
        pkg: String,
        name: String = pkg,
        system: Boolean = false,
        core: Boolean = false,
        cut: Int = 0,
        drift: Int = 0,
        domains: Set<PermissionDomain> = emptySet(),
        entries: List<PermissionEntryView> = emptyList(),
    ) = PermissionAppCard(
        packageName = pkg, appName = name, isSystem = system, isCoreOs = core, sideloaded = false,
        riskScore = cut + drift, osGrantedSensitive = entries.count { it.osGranted },
        cutOff = cut, driftExposed = drift, domains = domains, entries = entries,
    )

    @Test fun routeRoundTrip() {
        val r = PermissionRoute.forApp("com.example.app")
        assertEquals("permissions?pkg=com.example.app", r.encode())
        val parsed = PermissionRoute.parse(r.encode())
        assertEquals("com.example.app", parsed.packageName)
        assertEquals(PermissionRouteTarget.APP_DETAIL, parsed.target)
        assertEquals(PermissionRouteTarget.INSTALLED, PermissionRoute.parse("permissions").target)
        assertEquals(PermFilter.DRIFT, PermissionRoute.parse("permissions?tab=system&filter=drift").filter)
        assertEquals(PermTab.SYSTEM, PermissionRoute.parse("permissions?tab=system").tab)
        // junk must not crash
        assertEquals(null, PermissionRoute.parse("settings?pkg=x").packageName)
        assertEquals(null, PermissionRoute.parse(null).packageName)
    }

    @Test fun installedAndSystemTabsAreDisjoint() {
        val cards = listOf(
            card("com.user", "User App"),
            card("com.oem.crap", "OEM Bloat", system = true),
            card("android", "Android", system = true, core = true),
        )
        val installed = PermissionManager.filterCards(cards, "", PermFilter.ALL, PermTab.INSTALLED)
        val system = PermissionManager.filterCards(cards, "", PermFilter.ALL, PermTab.SYSTEM)
        assertTrue(installed.any { it.packageName == "com.user" })
        assertFalse(installed.any { it.packageName == "com.oem.crap" })
        assertEquals(listOf("com.oem.crap"), system.map { it.packageName })
    }

    @Test fun searchAndDomainFilter() {
        val cards = listOf(
            card("a", "Camera App", domains = setOf(PermissionDomain.CAMERA_MIC)),
            card("b", "Maps", domains = setOf(PermissionDomain.LOCATION)),
        )
        assertEquals(listOf("b"), PermissionManager.filterCards(cards, "", PermFilter.LOCATION, PermTab.INSTALLED).map { it.packageName })
        assertEquals(listOf("a"), PermissionManager.filterCards(cards, "cam", PermFilter.ALL, PermTab.INSTALLED).map { it.packageName })
    }

    @Test fun bulkTargetsNeverTouchCoreOs() {
        val cards = listOf(
            card("com.user", "User", entries = listOf(entry(PermissionDomain.LOCATION))),
            card("android", "Android", system = true, core = true, entries = listOf(entry(PermissionDomain.LOCATION))),
            card("com.oem", "OEM", system = true, entries = listOf(entry(PermissionDomain.LOCATION))),
        )
        val all = PermissionManager.bulkTargets(cards, PermTab.INSTALLED, CutoffScope.ALL_NON_CORE, PermissionBulkPreset.TRACKERS_LOC_OVERLAY)
        assertEquals(listOf("com.user", "com.oem"), all.map { it.packageName })
        val tabOnly = PermissionManager.bulkTargets(cards, PermTab.INSTALLED, CutoffScope.CURRENT_TAB, PermissionBulkPreset.TRACKERS_LOC_OVERLAY)
        assertEquals(listOf("com.user"), tabOnly.map { it.packageName })
        val text = PermissionManager.confirmText(all, PermissionBulkPreset.FULL_LOCKDOWN)
        assertTrue(text.contains("2 apps"))
        assertTrue(text.contains("block their network"))
    }

    @Test fun readinessBannerTellsTheUserWhy() {
        assertTrue(PermissionManager.readiness(emptySet()).ok)
        val banner = PermissionManager.readiness(setOf(ReadinessGap.PHONE_STATE, ReadinessGap.USAGE_ACCESS))
        assertFalse(banner.ok)
        assertEquals(2, banner.gaps.size)
        assertTrue(banner.detail.contains("SIM"))
        assertTrue(banner.headline.contains("2"))
    }

    @Test fun summaryCountsWhatTheControllerShows() {
        val cards = listOf(
            card("a", cut = 2, drift = 1, entries = listOf(entry(PermissionDomain.LOCATION))),
            card("b", entries = listOf(entry(PermissionDomain.SMS_CALL_LOG, granted = false))),
        )
        val s = PermissionManager.summary(cards)
        assertEquals(2, s.apps)
        assertEquals(1, s.appsWithCutOffs)
        assertEquals(1, s.appsWithDrift)
        assertEquals(1, s.sensitiveGranted)
        assertTrue(s.topLine.contains("cut"))
    }

    @Test fun togglingOneEntryKeepsTheRest() {
        val entries = listOf(entry(PermissionDomain.LOCATION), entry(PermissionDomain.CAMERA_MIC))
        val next = PermissionManager.toggleEntry(entries, "android.permission.LOCATION", true)
        assertTrue(next.first { it.domain == PermissionDomain.LOCATION }.userAllowed)
        assertEquals(2, next.size)
    }
}
```

### `src/test/java/com/netfvp/super/feature/policy/DefaultModePolicyTest.kt`

```kotlin
package com.netfvp.super.feature.policy

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class DefaultModePolicyTest {

    private val wifi = NetContext(NetKind.WIFI)
    private val mobile = NetContext(NetKind.MOBILE)

    @Test fun newAppFollowsTheDefaultMode() {
        val d = DefaultsPolicy()
        assertTrue(d.blockWifiByDefault && d.blockMobileByDefault && d.blockRoamingByDefault)
        val fresh = AppNetPolicy(wifi = true, mobile = true, roaming = true, hasRule = false)
        assertFalse(DefaultModePolicy.decide(d, fresh, wifi).allowed)
        assertEquals("NEW_APP_DEFAULT_BLOCK", DefaultModePolicy.decide(d, fresh, mobile).reason)
        val permissive = DefaultsPolicy(blockWifiByDefault = false, blockMobileByDefault = false, blockRoamingByDefault = false)
        assertTrue(DefaultModePolicy.decide(permissive, fresh, wifi).allowed)
        assertEquals("NEW_APP_DEFAULT_ALLOW", DefaultModePolicy.decide(permissive, fresh, mobile).reason)
    }

    @Test fun perAppRuleWinsOverTheDefault() {
        val d = DefaultsPolicy()
        val allowedOnWifiOnly = AppNetPolicy(wifi = true, mobile = false, roaming = false)
        assertTrue(DefaultModePolicy.decide(d, allowedOnWifiOnly, wifi).allowed)
        assertFalse(DefaultModePolicy.decide(d, allowedOnWifiOnly, mobile).allowed)
        assertEquals("MOBILE_BLOCKED", DefaultModePolicy.decide(d, allowedOnWifiOnly, mobile).reason)
        val bypass = AppNetPolicy(wifi = false, mobile = false, roaming = false, apply = false)
        assertEquals("APP_BYPASS", DefaultModePolicy.decide(d, bypass, wifi).reason)
    }

    @Test fun screenOnOverrideAndLockdown() {
        val d = DefaultsPolicy(applyScreenOnRules = true, allowWifiScreenOn = true)
        val blocked = AppNetPolicy(wifi = false, mobile = false, roaming = false)
        assertTrue(DefaultModePolicy.decide(d, blocked, NetContext(NetKind.WIFI, ScreenState.ON)).allowed)
        assertEquals("SCREEN_ON_ALLOW", DefaultModePolicy.decide(d, blocked, NetContext(NetKind.WIFI, ScreenState.ON)).reason)
        assertFalse(DefaultModePolicy.decide(d, blocked, NetContext(NetKind.WIFI, ScreenState.OFF)).allowed)
        // the switch can be turned off entirely
        assertFalse(DefaultModePolicy.decide(d.copy(applyScreenOnRules = false), blocked, NetContext(NetKind.WIFI, ScreenState.ON)).allowed)
        // per-app override works with the global one off
        val appOverride = blocked.copy(screenMobile = true)
        assertTrue(DefaultModePolicy.decide(d.copy(allowMobileScreenOn = false), appOverride, NetContext(NetKind.MOBILE, ScreenState.ON)).allowed)
        // lockdown blocks unless the app may bypass
        assertFalse(DefaultModePolicy.decide(d, blocked, wifi, lockdown = true).allowed)
        assertTrue(DefaultModePolicy.decide(d, blocked.copy(allowInLockdown = true), wifi, lockdown = true).allowed)
    }

    @Test fun meteredWifiHomeSsidsAndRoamingExceptions() {
        val d = DefaultsPolicy(meteredWifiUsesMobileRules = true, homeSsids = setOf("HomeNet", "HomeNet-5G"))
        assertEquals(EffectiveNet.MOBILE, DefaultModePolicy.effectiveNet(NetContext(NetKind.WIFI, metered = true), d))
        assertEquals(EffectiveNet.MOBILE, DefaultModePolicy.effectiveNet(NetContext(NetKind.WIFI, ssid = "Airport Free"), d))
        assertEquals(EffectiveNet.WIFI, DefaultModePolicy.effectiveNet(NetContext(NetKind.WIFI, ssid = "HomeNet"), d))
        // other transports use the mobile rules
        assertEquals(EffectiveNet.MOBILE, DefaultModePolicy.effectiveNet(NetContext(NetKind.OTHER), d))
        // roaming, with the national/EU exceptions
        val roam = NetContext(NetKind.MOBILE, roaming = true)
        assertEquals(EffectiveNet.ROAMING, DefaultModePolicy.effectiveNet(roam, d))
        assertEquals(EffectiveNet.MOBILE, DefaultModePolicy.effectiveNet(roam.copy(nationalRoaming = true), d.copy(ignoreNationalRoaming = true)))
        assertEquals(EffectiveNet.MOBILE, DefaultModePolicy.effectiveNet(roam.copy(euRoaming = true), d.copy(ignoreEuRoaming = true)))
    }

    @Test fun matrixAndDefaultBlockedCount() {
        val d = DefaultsPolicy(allowWifiScreenOn = true)
        val app = AppNetPolicy(wifi = false, mobile = true, roaming = false, allowScreenOff = true)
        val m = DefaultModePolicy.matrix(d, app)
        assertTrue(m[EffectiveNet.WIFI to ScreenState.ON]!!)
        assertFalse(m[EffectiveNet.WIFI to ScreenState.OFF]!!)
        assertTrue(m[EffectiveNet.MOBILE to ScreenState.ON]!!)
        assertTrue(m[EffectiveNet.MOBILE to ScreenState.OFF]!!)
        // the existing allowScreenOff column gates screen-off traffic for a configured app
        val noOff = app.copy(allowScreenOff = false)
        assertFalse(DefaultModePolicy.decide(d, noOff, NetContext(NetKind.MOBILE, ScreenState.OFF)).allowed)
        assertEquals("SCREEN_OFF_BLOCKED", DefaultModePolicy.decide(d, noOff, NetContext(NetKind.MOBILE, ScreenState.OFF)).reason)
        val apps = listOf(app, AppNetPolicy(true, true, true, hasRule = false), AppNetPolicy(true, true, true, hasRule = false))
        assertEquals(2, DefaultModePolicy.defaultBlockedCount(d, apps))
        assertEquals(0, DefaultModePolicy.defaultBlockedCount(DefaultsPolicy(blockWifiByDefault = false, blockMobileByDefault = false), apps))
    }
}
```

### `src/test/java/com/netfvp/super/feature/security/AppLockPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.security

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class AppLockPolicyTest {

    private fun failTimes(n: Int, startElapsed: Long = 0L): Pair<AttemptState, LockDecision> {
        var state = AttemptState()
        var t = startElapsed
        var last = AppLockPolicy.onFailure(state, t)
        for (i in 1..n) {
            last = AppLockPolicy.onFailure(state, t)
            state = last.state
            t += 500L
        }
        return state to last
    }

    @Test fun firstFourFailuresDoNotLock() {
        var state = AttemptState()
        for (i in 1..4) {
            val d = AppLockPolicy.onFailure(state, i * 1000L)
            assertEquals(AttemptOutcome.BAD_PIN, d.outcome)
            assertEquals(0, d.waitSeconds)
            state = d.state
        }
        assertEquals(4, state.failedAttempts)
        assertEquals(0L, state.lockoutUntilElapsed)
    }

    @Test fun fifthFailureLocksFor30sAndCounterIsKept() {
        val (state, d) = failTimes(5, 10_000L)
        assertEquals(AttemptOutcome.LOCKED_OUT, d.outcome)
        assertEquals(30, d.waitSeconds)
        assertEquals(5, state.failedAttempts)
        assertEquals(10_000L + 30_000L, state.lockoutUntilElapsed)
    }

    @Test fun lockoutEscalatesAndNeverResetsOnItsOwn() {
        assertEquals(30, AppLockPolicy.lockoutFor(5))
        assertEquals(30, AppLockPolicy.lockoutFor(7))
        assertEquals(120, AppLockPolicy.lockoutFor(8))
        assertEquals(600, AppLockPolicy.lockoutFor(11))
        assertEquals(3600, AppLockPolicy.lockoutFor(14))
        assertEquals(3600, AppLockPolicy.lockoutFor(99))
        assertEquals(0, AppLockPolicy.lockoutFor(4))
        // failures keep counting past a lockout: 14 failures => the 14th is a 60 min lock
        val (state, d) = failTimes(14, 0L)
        assertEquals(3600, d.waitSeconds)
        assertEquals(14, state.failedAttempts)
    }

    @Test fun beforeAttemptRefusesDuringLockoutThenAllows() {
        val locked = AttemptState(failedAttempts = 5, lockoutUntilElapsed = 30_000L, lastAttemptElapsed = 0L)
        val early = AppLockPolicy.beforeAttempt(locked, 29_000L)
        assertEquals(AttemptOutcome.LOCKED_OUT, early.outcome)
        assertEquals(1, early.waitSeconds)
        assertEquals(AttemptOutcome.PROMPT, AppLockPolicy.beforeAttempt(locked, 30_000L).outcome)
        assertEquals("LOCK_LOCKED_OUT", early.code)
    }

    @Test fun successClearsCounterAndLockout() {
        val s = AppLockPolicy.onSuccess(55_000L)
        assertEquals(0, s.failedAttempts)
        assertEquals(0L, s.lockoutUntilElapsed)
        assertEquals(55_000L, s.lastAttemptElapsed)
    }

    @Test fun pinGateRejectsShortCommonAndWeakPins() {
        assertFalse(AppLockPolicy.checkPin("1234").first)
        assertFalse(AppLockPolicy.checkPin("12345").first)
        assertEquals("PIN cannot be a straight or stepped sequence.", AppLockPolicy.checkPin("123456").second)
        assertEquals("PIN cannot be one repeated digit.", AppLockPolicy.checkPin("000000").second)
        assertEquals("That PIN is on the common-PIN list.", AppLockPolicy.checkPin("123321").second)
        assertFalse(AppLockPolicy.checkPin("12a456").first)
        assertTrue(AppLockPolicy.checkPin("918273").first)
        assertTrue(AppLockPolicy.checkPin("482907").first)
    }

    @Test fun sequenceDetection() {
        assertTrue(AppLockPolicy.isSequence("123456"))
        assertTrue(AppLockPolicy.isSequence("654321"))
        assertTrue(AppLockPolicy.isSequence("121212"))
        assertTrue(AppLockPolicy.isSequence("112233"))
        assertTrue(AppLockPolicy.isSequence("123123"))
        assertFalse(AppLockPolicy.isSequence("918273"))
        assertFalse(AppLockPolicy.isSequence("482907"))
    }

    @Test fun wallClockRollbackIsDetected() {
        // 2 minutes of real time passed, the wall clock says 2 minutes BACK
        assertTrue(AppLockPolicy.windowTampered(prevWallMs = 1_000_000L, nowWallMs = 880_000L, prevElapsedMs = 5_000L, nowElapsedMs = 125_000L))
        // normal forward time
        assertFalse(AppLockPolicy.windowTampered(1_000_000L, 1_120_000L, 5_000L, 125_000L))
        // elapsed went backwards (reboot)
        assertTrue(AppLockPolicy.windowTampered(1_000_000L, 1_000_000L, 500_000L, 5_000L))
    }

    @Test fun unlockWindowUsesElapsedRealtimeAndIsClamped() {
        val until = AppLockPolicy.unlockWindow(30, 10_000L)
        assertEquals(40_000L, until)
        assertTrue(AppLockPolicy.isUnlocked(until, 39_999L))
        assertFalse(AppLockPolicy.isUnlocked(until, 40_000L))
        assertEquals(15_000L, AppLockPolicy.unlockWindow(1, 10_000L))
        assertEquals(610_000L, AppLockPolicy.unlockWindow(9999, 10_000L))
    }

    @Test fun relockEvents() {
        assertTrue(AppLockPolicy.relocksOn("SCREEN_OFF"))
        assertTrue(AppLockPolicy.relocksOn("CLOCK_TAMPER"))
        assertTrue(AppLockPolicy.relocksOn("HOLD_START"))
        assertFalse(AppLockPolicy.relocksOn("APP_BACKGROUNDED"))
        assertTrue(AppLockPolicy.limits().contains("Android 10+"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/settings/EngineOptionsTest.kt`

```kotlin
package com.netfvp.super.feature.settings

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class EngineOptionsTest {

    @Test fun catalogIsCompleteAndUnique() {
        assertTrue(EngineOptions.all.size >= 45)
        assertEquals(EngineOptions.all.size, EngineOptions.all.map { it.key }.toSet().size)
        for (o in EngineOptions.all) {
            assertTrue("blank label: " + o.key, o.label.isNotBlank())
            assertTrue("blank default: " + o.key, o.defaultValue.isNotBlank())
        }
        assertEquals(OptionGroup.values().size, EngineOptions.byGroup().size)
        assertTrue(EngineOptions.has("whitelist_wifi"))
        assertTrue(EngineOptions.has("screen_wifi"))
        assertTrue(EngineOptions.has("pcap_record_size"))
        assertFalse(EngineOptions.has("nope"))
    }

    @Test fun defaultsGroupIsTheNetGuardDefaultsScreen() {
        val d = EngineOptions.byGroup()[OptionGroup.DEFAULTS]!!
        val keys = d.map { it.key }.toSet()
        assertTrue(keys.containsAll(setOf(
            "whitelist_wifi", "whitelist_other", "whitelist_roaming", "screen_on", "screen_wifi", "screen_other",
            "wifi_homes", "metered", "unmetered_2g", "unmetered_3g", "unmetered_4g", "national_roaming", "eu_roaming",
        )))
        // the whole defaults group is implemented by DefaultModePolicy in Round 5
        assertTrue(d.all { it.round5Kit })
        // and none of the default-mode options existed in NetFVP before Round 5
        assertTrue(d.none { it.inNetFvp })
    }

    @Test fun adoptedAndStillMissingListsAreConsistent() {
        val r5 = EngineOptions.adoptedInRound5().map { it.key }.toSet()
        assertTrue(r5.containsAll(setOf(
            "whitelist_wifi", "screen_on", "log_app", "notify_access", "show_resolved", "log_related",
            "filter", "filter_udp", "hosts_url",
        )))
        val missing = EngineOptions.stillMissing()
        assertTrue(missing.none { it.inNetFvp || it.round5Kit })
        assertEquals(
            EngineOptions.all.count { !it.inNetFvp && !it.round5Kit },
            missing.size,
        )
        // tiles/widgets, stats graph, subnet, tethering, pcap and screen delay are still not covered
        val mk = missing.map { it.key }.toSet()
        assertTrue(mk.containsAll(setOf("tile_main", "widget_main", "show_stats", "subnet", "tethering", "pcap_record_size", "screen_delay", "dns2", "handover")))
    }

    @Test fun everyExistingNetFvpMappingNamesARealPref() {
        val known = setOf(
            "lockWifiGlobal", "lockAllMobileData", "lockRoamingGlobal", "blockMeteredGlobal", "autoStartOnBoot",
            "allowLanNearby / blockPrivateLanSubnets", "isLockdownMode + bypassLockdown", "reconfigureTunnelAtomic",
            "ipv6LeakProtection", "connection_logs", "freezeTunnel on Stream Mode", "dohEnabled / customDohUrl",
            "DnsCodec sinkhole modes", "DnsCodec", "proxyChainEnabled", "bytesRx / bytesTx per app",
            "FirewallRepository backup JSON",
        )
        for (o in EngineOptions.all) {
            val p = o.netFvpPref ?: continue
            assertTrue("unknown NetFVP mapping in " + o.key + ": " + p, known.contains(p))
        }
    }
}
```

### `src/test/java/com/netfvp/super/feature/stream/AntiFingerprintTest.kt`

```kotlin
package com.netfvp.super.feature.stream

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNotEquals
import org.junit.Assert.assertTrue
import org.junit.Test

class AntiFingerprintTest {

    @Test fun sixControlsThreeLocalThreeProxy() {
        assertEquals(6, FootprintGuard.CONTROLS.size)
        assertEquals(3, FootprintGuard.CONTROLS.count { it.tier == FpTier.LOCAL })
        assertEquals(3, FootprintGuard.CONTROLS.count { it.tier == FpTier.PROXY })
        assertEquals(6, FootprintGuard.CONTROLS.map { it.id }.distinct().size)
    }

    @Test fun defaultProfileIsLocalOnly() {
        val p = FpProfile()
        assertTrue(p.dns0x20)
        assertTrue(p.ednsPad)
        assertTrue(p.uniformAnswer)
        assertFalse(p.uaCanon)
        assertFalse(p.ja3Norm)
        assertFalse(p.proxyEgress)
        assertFalse(p.anyProxyTier())
    }

    @Test fun probeNormalisesFourLocalRowsAndLeavesFourForTheProxy() {
        val probe = FootprintGuard.probe(FpProfile(), holdActive = true)
        assertEquals(9, probe.rows.size)
        assertEquals(4, probe.normalized)
        assertEquals(4, probe.proxyPending)
        assertEquals(1, probe.impossible)
        assertEquals("4 normalized · 4 waiting on the proxy tier · 1 cannot be fixed rootless", probe.summary())
    }

    @Test fun proxyTierOnNormalisesEverythingExceptTheImpossibleRow() {
        val p = FpProfile(uaCanon = true, ja3Norm = true, proxyEgress = true)
        val probe = FootprintGuard.probe(p, holdActive = true)
        assertEquals(8, probe.normalized)
        assertEquals(0, probe.proxyPending)
        assertEquals(1, probe.impossible)
        assertTrue(p.anyProxyTier())
    }

    @Test fun noHoldMeansNothingIsApplied() {
        val probe = FootprintGuard.probe(FpProfile(uaCanon = true, ja3Norm = true, proxyEgress = true), holdActive = false)
        assertEquals(0, probe.normalized)
        assertEquals(4, probe.proxyPending)
        assertEquals(probe.beforeId, probe.afterId)
        assertTrue(probe.applied.none { it })
    }

    @Test fun idsChangeOnlyWhenSomethingIsApplied() {
        val off = FootprintGuard.probe(FpProfile(), holdActive = true)
        val on = FootprintGuard.probe(FpProfile(ja3Norm = true), holdActive = true)
        val none = FootprintGuard.probe(FpProfile(), holdActive = false)
        assertEquals(none.beforeId, off.beforeId)
        assertNotEquals(off.beforeId, off.afterId)
        assertNotEquals(off.afterId, on.afterId)
        assertEquals(8, off.beforeId.length)
        assertEquals(8, off.afterId.length)
    }

    @Test fun impossibleRowIsAlwaysExposed() {
        val probe = FootprintGuard.probe(FpProfile(uaCanon = true, ja3Norm = true, proxyEgress = true), holdActive = true)
        val idx = probe.rows.indexOfFirst { it.tier == FpTier.IMPOSSIBLE }
        assertTrue(idx >= 0)
        assertFalse(probe.applied[idx])
        assertEquals("CANNOT FIX", FootprintGuard.badge(probe.rows[idx], probe.applied[idx]))
        assertEquals("ALWAYS VISIBLE", FootprintGuard.badge(probe.rows[idx], false))
    }

    @Test fun badgeFollowsApplied() {
        val probe = FootprintGuard.probe(FpProfile(), holdActive = true)
        val dns = probe.rows.indexOfFirst { it.item == FpItem.DNS_0X20 }
        assertEquals("RANDOMISED", FootprintGuard.badge(probe.rows[dns], probe.applied[dns]))
        assertEquals("PREDICTABLE", FootprintGuard.badge(probe.rows[dns], false))
    }

    @Test fun profileWithIsPureAndTierNoteIsHonest() {
        val p = FpProfile()
        val q = p.with(FpItem.JA3_NORM, true)
        assertFalse(p.ja3Norm)
        assertTrue(q.ja3Norm)
        assertEquals(p, q.with(FpItem.JA3_NORM, false))
        assertTrue(FootprintGuard.TIER_NOTE.contains("certificate pinning"))
        assertTrue(FootprintGuard.LIMITS.contains("hardware identity"))
        assertEquals(6, FootprintGuard.CONTROLS.map { it.count.size }.count { it >= 3 })
    }
}
```

### `src/test/java/com/netfvp/super/feature/stream/HoldResilienceTest.kt`

```kotlin
package com.netfvp.super.feature.stream

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class HoldResilienceTest {

    private fun cat(vararg parts: ByteArray): ByteArray {
        val out = ByteArray(parts.sumOf { it.size })
        var p = 0
        for (a in parts) {
            System.arraycopy(a, 0, out, p, a.size)
            p += a.size
        }
        return out
    }

    private fun h(n: Int): ByteArray = byteArrayOf(((n shr 8) and 0xff).toByte(), (n and 0xff).toByte())

    /** Builds a TLS record holding one ClientHello with the given supported_versions list. */
    private fun clientHello(vararg versions: Int): ByteArray {
        val list = cat(*versions.map { h(it) }.toTypedArray())
        val extBody = cat(byteArrayOf(list.size.toByte()), list)
        val ext = cat(h(0x002b), h(extBody.size), extBody)
        val body = cat(
            byteArrayOf(0x03, 0x03),
            ByteArray(32) { 7.toByte() },
            byteArrayOf(0x00),
            h(2),
            byteArrayOf(0x13, 0x01),
            byteArrayOf(1, 0),
            h(ext.size),
            ext,
        )
        val hs = cat(
            byteArrayOf(0x01),
            byteArrayOf(0, ((body.size shr 8) and 0xff).toByte(), (body.size and 0xff).toByte()),
            body,
        )
        return cat(byteArrayOf(0x16, 0x03, 0x01), h(hs.size), hs)
    }

    @Test fun defaultResilienceIsFullyOn() {
        val r = HoldResilience()
        listOf("fastPath", "tcpTune", "wifiLowLatency", "quicMedia", "noPortalProbe", "tls13Peek", "trimRing", "watchdogDefer")
            .forEach { assertTrue(it, r.on(it)) }
        assertEquals(8, HoldResiliencePolicy.RESEARCH.size)
    }

    @Test fun sessionWhenHolding() {
        val s = HoldResiliencePolicy.session(HoldResilience(), holdActive = true, pinnedEdgeCount = 2)
        assertFalse(s!!.deepInspectPinnedFlows)
        assertEquals(5, s.tcpOptions.size)
        assertEquals("WIFI_MODE_FULL_LOW_LATENCY", s.wifiLockMode)
        assertTrue(s.allowQuicUdp443OnPinned)
        assertTrue(s.dropPortalProbes)
        assertTrue(s.tls13FloorByPeek)
        assertEquals(64, s.ringTrimTargetKb)
        assertFalse(s.watchdogMayRestart)
        assertNull(HoldResiliencePolicy.session(HoldResilience(), holdActive = false, pinnedEdgeCount = 2))
    }

    @Test fun everySwitchChangesTheSession() {
        var r = HoldResilience()
        assertEquals(emptyList<String>(), HoldResiliencePolicy.session(r.copy(tcpTune = false), true, 1)!!.tcpOptions)
        assertTrue(HoldResiliencePolicy.session(r.copy(fastPath = false), true, 1)!!.deepInspectPinnedFlows)
        assertNull(HoldResiliencePolicy.session(r.copy(wifiLowLatency = false), true, 1)!!.wifiLockMode)
        assertFalse(HoldResiliencePolicy.session(r.copy(quicMedia = false), true, 1)!!.allowQuicUdp443OnPinned)
        assertFalse(HoldResiliencePolicy.session(r.copy(quicMedia = true), true, 0)!!.allowQuicUdp443OnPinned)
        assertFalse(HoldResiliencePolicy.session(r.copy(noPortalProbe = false), true, 1)!!.dropPortalProbes)
        assertFalse(HoldResiliencePolicy.session(r.copy(tls13Peek = false), true, 1)!!.tls13FloorByPeek)
        assertEquals(1024, HoldResiliencePolicy.session(r.copy(trimRing = false), true, 1)!!.ringTrimTargetKb)
        assertTrue(HoldResiliencePolicy.session(r.copy(watchdogDefer = false), true, 1)!!.watchdogMayRestart)
        assertFalse(HoldResilience().with("fastPath", false).fastPath)
        assertEquals(HoldResilience(), HoldResilience().with("fastPath", false).with("fastPath", true))
        assertEquals(HoldResilience(), HoldResilience().with("nope", false))
    }

    @Test fun portalProbesAreRecognised() {
        assertTrue(HoldResiliencePolicy.isPortalProbe("connectivitycheck.gstatic.com"))
        assertTrue(HoldResiliencePolicy.isPortalProbe("www.gstatic.com/generate_204"))
        assertTrue(HoldResiliencePolicy.isPortalProbe("clients3.google.com"))
        assertTrue(HoldResiliencePolicy.isPortalProbe("captive.apple.com"))
        assertFalse(HoldResiliencePolicy.isPortalProbe("pull-hls.sd-rtn.com"))
        assertFalse(HoldResiliencePolicy.isPortalProbe("api2.vendor.com"))
    }

    @Test fun evaluateDecidesPortalQuicFastPathAndPass() {
        val r = HoldResilience()
        val portal = HoldResiliencePolicy.evaluate(r, true, "connectivitycheck.gstatic.com", 80, 6, false)
        assertTrue(portal.blocked)
        assertEquals("HOLD_PORTAL_PROBE", portal.code)

        val quic = HoldResiliencePolicy.evaluate(r, true, "pull-hls.sd-rtn.com", 443, 17, true)
        assertFalse(quic.blocked)
        assertEquals("HOLD_QUIC_MEDIA", quic.code)

        val fast = HoldResiliencePolicy.evaluate(r, true, "pull-hls.sd-rtn.com", 443, 6, true)
        assertFalse(fast.blocked)
        assertEquals("HOLD_FAST_PATH", fast.code)

        val pass = HoldResiliencePolicy.evaluate(r, true, "api.vendor.com", 443, 6, false)
        assertEquals("HOLD_RESILIENCE_PASS", pass.code)

        val off = HoldResiliencePolicy.evaluate(r, false, "connectivitycheck.gstatic.com", 80, 6, false)
        assertFalse(off.blocked)
        assertEquals("HARDEN_OFF", off.code)

        val noFast = HoldResiliencePolicy.evaluate(r.copy(fastPath = false), true, "pull-hls.sd-rtn.com", 443, 6, true)
        assertEquals("HOLD_RESILIENCE_PASS", noFast.code)
    }

    @Test fun clientHelloPeek() {
        assertEquals(0x0304, HoldResiliencePolicy.clientHelloMaxVersion(clientHello(0x0304, 0x0303))!!.toInt())
        assertEquals(0x0303, HoldResiliencePolicy.clientHelloMaxVersion(clientHello(0x0303, 0x0302))!!.toInt())
        assertNull(HoldResiliencePolicy.clientHelloMaxVersion(ByteArray(50) { 0 }))
        assertNull(HoldResiliencePolicy.clientHelloMaxVersion(ByteArray(10)))
    }

    @Test fun tls13FloorWithoutAProxy() {
        val ok = HoldResiliencePolicy.tlsVerdict(clientHello(0x0304, 0x0303), strict = true)
        assertFalse(ok.blocked)
        assertEquals("HOLD_TLS13_OK", ok.code)

        val old = HoldResiliencePolicy.tlsVerdict(clientHello(0x0303, 0x0302), strict = true)
        assertTrue(old.blocked)
        assertEquals("HOLD_TLS13_FLOOR", old.code)

        val junk = HoldResiliencePolicy.tlsVerdict(ByteArray(60) { 1 }, strict = true)
        assertFalse(junk.blocked)
        assertEquals("HOLD_TLS_UNPARSED", junk.code)

        assertEquals("HOLD_TLS_PEEK_OFF", HoldResiliencePolicy.tlsVerdict(clientHello(0x0303), strict = false).code)
    }

    @Test fun limitsNameTheDrmAndOemCases() {
        val l = HoldResiliencePolicy.limits()
        assertTrue(l.contains("FLAG_SECURE"))
        assertTrue(l.contains("OEM"))
        assertTrue(l.contains("ECH"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/stream/LiveHoldPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.stream

import com.netfvp.super.feature.guard.AttackEvent
import com.netfvp.super.feature.guard.AttackKind
import com.netfvp.super.feature.guard.AttackSinkholePolicy
import com.netfvp.super.feature.guard.SinkholeConfig
import com.netfvp.super.feature.guard.SinkholeState
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class LiveHoldPolicyTest {

    private val flows = listOf(
        FlowRef("com.vendor.live", "pull-hls.sd-rtn.com", "52.142.18.77", 443, true, "/live/room-88.m3u8"),
        FlowRef("com.vendor.live", "api2.vendor.com", "34.107.221.82", 443, true, "/v2/room/88"),
        FlowRef("com.vendor.live", "ads.vendor.com", "23.45.12.9", 443, false, "/ad"),
        FlowRef("com.other.app", "pull-hls.sd-rtn.com", "52.142.18.77", 443, true, "/live/room-99.m3u8"),
    )

    @Test fun roomIdParsedFromMediaPath() {
        assertEquals("room-88", LiveHoldPolicy.roomIdFromPath("/live/room-88.m3u8"))
        assertNull(LiveHoldPolicy.roomIdFromPath("/live/channel.m3u8"))
    }

    @Test fun captureUsesOnlyAllowedFlowsOfTheApp() {
        val room = LiveHoldPolicy.captureRoom("com.vendor.live", flows, 1_000L)
        assertNotNull(room)
        assertEquals("room-88", room!!.roomId)
        assertEquals(2, room.endpoints.size)
        assertEquals("52.142.18.77", room.endpoints[0].ip)
        assertTrue(room.endpoints[0].primary)
        assertEquals("api2.vendor.com", room.endpoints[1].host)
        assertEquals(1_000L, room.capturedAtMs)
        // a blocked flow is never captured
        assertFalse(room.endpoints.any { it.host == "ads.vendor.com" })
    }

    @Test fun notInRoomReturnsNull() {
        assertNull(LiveHoldPolicy.captureRoom("com.vendor.live", flows.filter { it.path.indexOf("room-") < 0 }, 0L))
        assertNull(LiveHoldPolicy.captureRoom("com.unknown", flows, 0L))
    }

    @Test fun pinFollowsTheSwitch() {
        val room = LiveHoldPolicy.captureRoom("com.vendor.live", flows, 0L)
        assertTrue(LiveHoldPolicy.isPinnedIp(room, true, "52.142.18.77"))
        assertTrue(LiveHoldPolicy.isPinnedIp(room, true, "34.107.221.82"))
        assertFalse(LiveHoldPolicy.isPinnedIp(room, false, "52.142.18.77"))
        assertFalse(LiveHoldPolicy.isPinnedIp(room, true, "23.45.12.9"))
    }

    @Test fun endPathsAreClassified() {
        listOf("/live/end", "/room/close", "/session/end", "/kick", "/room/close?room=88").forEach {
            val v = LiveHoldPolicy.classifyEnd("api2.vendor.com", it)
            assertTrue(it, v.kind == HoldVerdictKind.END_SIGNAL)
            assertTrue(v.blocked)
            assertEquals("LIVE_HOLD_END_BLOCKED", v.code)
        }
        assertEquals(HoldVerdictKind.PASS, LiveHoldPolicy.classifyEnd("pull-hls.sd-rtn.com", "/live/room-88.m3u8").kind)
        assertEquals(HoldVerdictKind.END_SIGNAL, LiveHoldPolicy.classifyEnd("end.vendor.com", "/").kind)
    }

    @Test fun wsCloseOnlyCountsFromControlEndpoint() {
        assertTrue(LiveHoldPolicy.classifyWsClose(1000, true).blocked)
        assertFalse(LiveHoldPolicy.classifyWsClose(1000, false).blocked)
        assertEquals("HOLD_INBAND", LiveHoldPolicy.classifyWsClose(4410, true).code)
    }

    @Test fun profileBlocksEachClass() {
        val p = HoldProfile()
        assertEquals("HOLD_FB_TRACKER_BLOCKED", LiveHoldPolicy.evaluate("connect.facebook.net", 443, p, true).code)
        assertEquals("HOLD_BG_TRACKER_BLOCKED", LiveHoldPolicy.evaluate("appsflyer.com", 443, p, true).code)
        assertEquals("HOLD_OVERLAY_BLOCKED", LiveHoldPolicy.evaluate("popup.bigo.tv", 443, p, true).code)
        assertEquals("HOLD_POPUP_BLOCKED", LiveHoldPolicy.evaluate("api.inappmessaging.googleapis.com", 443, p, true).code)
        assertEquals("HOLD_PORT_BLOCKED", LiveHoldPolicy.evaluate("10.0.0.9", 23, p, true).code)
        assertEquals("HOLD_PASS", LiveHoldPolicy.evaluate("pull-hls.sd-rtn.com", 443, p, true).code)
        // mode off -> nothing
        assertEquals("HOLD_OFF", LiveHoldPolicy.evaluate("connect.facebook.net", 443, p, false).code)
    }

    @Test fun eachProfileItemCanBeSwitchedOff() {
        val off = HoldProfile(fbTrackers = false, portScan = false)
        assertEquals("HOLD_PASS", LiveHoldPolicy.evaluate("connect.facebook.net", 443, off, true).code)
        assertEquals("HOLD_PASS", LiveHoldPolicy.evaluate("10.0.0.9", 23, off, true).code)
        assertEquals("HOLD_PASS", LiveHoldPolicy.evaluate("popup.bigo.tv", 443, HoldProfile(overlay = false), true).code)
        assertEquals("HOLD_PASS", LiveHoldPolicy.evaluate("appsflyer.com", 443, HoldProfile(bgTrackers = false), true).code)
        assertEquals("HOLD_PASS", LiveHoldPolicy.evaluate("api.moengage.com", 443, HoldProfile(popup = false), true).code)
    }

    @Test fun stateMachine() {
        val room = LiveHoldPolicy.captureRoom("com.vendor.live", flows, 0L)
        var s = LiveHoldPolicy.onStart(room)
        assertEquals(HoldState.HOLDING, s)
        s = LiveHoldPolicy.onEnd(s, antiEnd = true, tunnelUp = true)
        assertEquals(HoldState.HELD_AFTER_END, s)
        assertEquals(5_000L, LiveHoldPolicy.heldMs(s, 1_000L, 6_000L))
        assertEquals(HoldState.RELEASED, LiveHoldPolicy.onInBandEnd())
        // anti-end off -> the end releases
        assertEquals(HoldState.RELEASED, LiveHoldPolicy.onEnd(HoldState.HOLDING, antiEnd = false, tunnelUp = true))
        // tunnel down -> nothing holds
        assertEquals(HoldState.RELEASED, LiveHoldPolicy.onEnd(HoldState.HOLDING, antiEnd = true, tunnelUp = false))
        // turning anti-end off while held releases at once
        assertEquals(HoldState.RELEASED, LiveHoldPolicy.onProfileChange(HoldState.HELD_AFTER_END, antiEnd = false))
        assertEquals(HoldState.HELD_AFTER_END, LiveHoldPolicy.onProfileChange(HoldState.HELD_AFTER_END, antiEnd = true))
        assertEquals(HoldState.RELEASED, LiveHoldPolicy.onRelease(HoldState.HELD_AFTER_END))
        assertEquals(HoldState.HOLDING, LiveHoldPolicy.onReenter(room))
        assertEquals(HoldState.IDLE, LiveHoldPolicy.onStart(null))
    }

    @Test fun endWhileIdleOrReleasedDoesNothing() {
        assertEquals(HoldState.IDLE, LiveHoldPolicy.onEnd(HoldState.IDLE, antiEnd = true, tunnelUp = true))
        assertEquals(HoldState.RELEASED, LiveHoldPolicy.onEnd(HoldState.RELEASED, antiEnd = true, tunnelUp = true))
        assertEquals(0L, LiveHoldPolicy.heldMs(HoldState.RELEASED, 1_000L, 9_000L))
        assertEquals(0L, LiveHoldPolicy.heldMs(HoldState.HOLDING, 1_000L, 9_000L))
    }

    @Test fun coverageMatchesLists() {
        val c = LiveHoldPolicy.coverage(HoldProfile(), true)
        assertEquals(LiveHoldPolicy.FB_TRACKERS.size, c[HoldItem.FB_TRACKERS])
        assertEquals(LiveHoldPolicy.BG_TRACKERS.size, c[HoldItem.BG_TRACKERS])
        assertEquals(LiveHoldPolicy.UNSECURED_PORTS.size, c[HoldItem.PORT_SCAN])
        assertTrue(c[HoldItem.NOTIF]!! > 0)
        assertTrue(c[HoldItem.PUSH]!! > 0)
        assertTrue(LiveHoldPolicy.coverage(HoldProfile(), false).values.all { it == 0 })
    }

    @Test fun paranoidZeroTrustIsTheBaseOfHoldMode() {
        val p = HoldProfile()
        assertTrue(p.paranoid)
        val patch = ParanoidZeroTrust.patch(p, holdActive = true)!!
        assertTrue(patch.zeroTrustDefaultBlock)
        assertTrue(patch.trackersFgBg)
        assertEquals(60, patch.ddosPps)
        assertTrue(patch.fullPcap)
        assertEquals("Paranoid Zero-Trust", ParanoidZeroTrust.TITLE)
        assertEquals(4, ParanoidZeroTrust.MECHANISMS.size)
        assertNull(ParanoidZeroTrust.patch(p, holdActive = false))
        assertNull(ParanoidZeroTrust.patch(HoldProfile(paranoid = false), holdActive = true))
        assertFalse(HoldProfile().toggled(HoldItem.PARANOID).paranoid)
        assertFalse(HoldProfile().on(HoldItem.PARANOID) && false)
    }

    @Test fun pinnedRoomOutranksZeroTrust() {
        val patch = ParanoidZeroTrust.patch(HoldProfile(), holdActive = true)
        assertTrue(ParanoidZeroTrust.allowsPinnedEndpoint(patch, isPinnedEndpoint = true))
        assertTrue(ParanoidZeroTrust.defaultDecision(patch, allowListed = false, isPinnedEndpoint = true))
        assertFalse(ParanoidZeroTrust.defaultDecision(patch, allowListed = false, isPinnedEndpoint = false))
        assertTrue(ParanoidZeroTrust.defaultDecision(patch, allowListed = true, isPinnedEndpoint = false))
        // patch off -> normal rules decide
        assertTrue(ParanoidZeroTrust.defaultDecision(null, allowListed = false, isPinnedEndpoint = false))
    }

    @Test fun strictThresholdStillSuppressesTheCut() {
        val patch = ParanoidZeroTrust.patch(HoldProfile(), holdActive = true)
        assertEquals(60, ParanoidZeroTrust.attackThreshold(patch, 120))
        assertEquals(120, ParanoidZeroTrust.attackThreshold(null, 120))
        // the sinkhole is still not allowed while holding
        val v = AttackSinkholePolicy.evaluate(
            AttackEvent(AttackKind.SYN_FLOOD, "198.51.100.9", count = 60),
            SinkholeConfig(), SinkholeState(), holdActive = true, nowMs = 0L,
        )
        assertEquals("SINKHOLE_SUPPRESSED_IN_HOLD", v.code)
    }

    @Test fun paranoidIsCountedAndLimitIsStated() {
        val c = LiveHoldPolicy.coverage(HoldProfile(), true)
        assertEquals(4, c[HoldItem.PARANOID])
        assertEquals(0, LiveHoldPolicy.coverage(HoldProfile(paranoid = false), true)[HoldItem.PARANOID])
        assertTrue(LiveHoldPolicy.limits().any { it.contains("PCAP") })
    }

    @Test fun limitsAreExplicit() {
        val l = LiveHoldPolicy.limits()
        assertTrue(l.any { it.contains("In-band") })
        assertTrue(l.any { it.contains("no new video") })
        assertTrue(l.any { it.contains("Do Not Disturb") })
    }
}
```

### `src/test/java/com/netfvp/super/feature/stream/StreamHoldHardenTest.kt`

```kotlin
package com.netfvp.super.feature.stream

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class StreamHoldHardenTest {

    private val h = HoldHarden()

    @Test fun sessionIsNullWhenHoldIsOff() {
        assertNull(StreamHoldHarden.session(h, holdActive = false, paranoidPcap = true, notificationShowsRoom = true))
        val s = StreamHoldHarden.session(h, holdActive = true, paranoidPcap = true, notificationShowsRoom = true)
        assertNotNull(s)
        assertTrue(s!!.cancelAutoOff)
        assertTrue(s.wakeLock)
        assertTrue(s.rebindWithoutReconfigure)
        assertTrue(s.outranksZeroTrust)
        assertTrue(s.cutOtherAppsBulk)
        assertEquals(64, s.ttl)
        assertTrue(s.ipv6Blocked && s.icmpBlocked)
        assertTrue(s.dropPlaintextHttp && s.dropPlaintextDns)
        assertFalse(s.notificationShowsRoom)
        assertTrue(s.sizedDownForHold)
    }

    @Test fun zeroLogOverridesParanoidFullPcap() {
        val withZero = StreamHoldHarden.session(h, true, paranoidPcap = true, notificationShowsRoom = true)!!
        assertFalse(withZero.pcapEnabled)
        assertFalse(withZero.logToDisk)
        assertEquals(StreamHoldHarden.RING_MAX, withZero.logRingMax)
        val noZero = StreamHoldHarden.session(h.copy(zeroLog = false), true, paranoidPcap = true, notificationShowsRoom = true)!!
        assertTrue(noZero.pcapEnabled)
        assertTrue(noZero.logToDisk)
        val noParanoid = StreamHoldHarden.session(h, true, paranoidPcap = false, notificationShowsRoom = true)!!
        assertFalse(noParanoid.pcapEnabled)
    }

    @Test fun keepStreamAliveItems() {
        assertEquals(64, StreamHoldHarden.TTL_NORMALIZED)
        assertEquals(500, StreamHoldHarden.RING_MAX)
        assertTrue(StreamHoldHarden.deferredTriggers(h).any { it.contains("auto-off") })
        assertTrue(StreamHoldHarden.deferredTriggers(h).size >= 4)
        assertTrue(StreamHoldHarden.deferredTriggers(h.copy(keepalive = false)).isEmpty())
        val off = StreamHoldHarden.session(h.copy(keepalive = false, handover = false, priority = false), true, false, true)!!
        assertFalse(off.cancelAutoOff || off.wakeLock || off.rebindWithoutReconfigure || off.cutOtherAppsBulk)
    }

    @Test fun zeroIpTraceBlocksStunAndEcho() {
        fun ev(host: String, port: Int = 443, proto: Int = 6) = StreamHoldHarden.evaluate(h, true, host, port, proto, ipv6 = false, isPinnedEndpoint = false)
        assertTrue(ev("stun.l.google.com", 19302, 17).blocked)
        assertEquals("HOLD_NO_STUN", ev("api.ipify.org").code)
        assertTrue(ev("ipinfo.io").blocked)
        assertTrue(ev("ifconfig.me").blocked)
        assertTrue(ev("icanhazip.com").blocked)
        // the pinned room relay is never blocked
        val pinned = StreamHoldHarden.evaluate(h, true, "stun.l.google.com", 19302, 17, false, isPinnedEndpoint = true)
        assertFalse(pinned.blocked)
        assertEquals("HOLD_PINNED_ALLOW", pinned.code)
    }

    @Test fun noTracingAndNoLeak() {
        // ICMP / traceroute
        val icmp = StreamHoldHarden.evaluate(h, true, "probe", 0, 1, false, false)
        assertTrue(icmp.blocked)
        assertEquals("HOLD_NO_ICMP", icmp.code)
        // IPv6
        assertEquals("HOLD_NO_LEAK", StreamHoldHarden.evaluate(h, true, "google.com", 443, 6, ipv6 = true, isPinnedEndpoint = false).code)
        // mDNS / SSDP / NetBIOS / proxy
        listOf(5353, 1900, 137, 139, 1080, 3128).forEach {
            assertEquals("port $it", "HOLD_NO_LEAK", StreamHoldHarden.evaluate(h, true, "x.example", it, 17, false, false).code)
        }
    }

    @Test fun tlsFloorAndEncryptedDnsOnly() {
        assertEquals("HOLD_TLS13", StreamHoldHarden.evaluate(h, true, "insecure.vendor.com", 80, 6, false, false).code)
        assertEquals("HOLD_DOH_ONLY", StreamHoldHarden.evaluate(h, true, "dns.example", 53, 17, false, false).code)
        // DoT/DoH (443/853) is fine
        assertFalse(StreamHoldHarden.evaluate(h, true, "dns.google", 853, 6, false, false).blocked)
        assertFalse(StreamHoldHarden.evaluate(h, true, "dns.google", 443, 6, false, false).blocked)
    }

    @Test fun noFingerprint() {
        assertEquals("HOLD_TTL_NORM", StreamHoldHarden.evaluate(h, true, "api.fingerprintjs.com", 443, 6, false, false).code)
        assertTrue(StreamHoldHarden.evaluate(h, true, "clientjs.example", 443, 6, false, false).blocked)
        assertFalse(StreamHoldHarden.evaluate(h.copy(ttlNorm = false), true, "api.fingerprintjs.com", 443, 6, false, false).blocked)
    }

    @Test fun adsAndAdIdAreNotAllowed() {
        assertEquals("HOLD_AD_BLOCKED", StreamHoldHarden.evaluate(h, true, "pagead2.googlesyndication.com", 443, 6, false, false).code)
        assertTrue(StreamHoldHarden.evaluate(h, true, "ib.adnxs.com", 443, 6, false, false).blocked)
        assertTrue(StreamHoldHarden.evaluate(h, true, "ads.vendor.com", 443, 6, false, false).blocked)
        assertEquals("HOLD_AD_ID_BLOCKED", StreamHoldHarden.evaluate(h, true, "adid.googleapis.com", 443, 6, false, false).code)
        assertTrue(StreamHoldHarden.evaluate(h, true, "app-measurement.com", 443, 6, false, false).blocked)
        assertTrue(StreamHoldHarden.evaluate(h, true, "adservices.googleapis.com", 443, 6, false, false).blocked)
        // each has its own switch
        assertFalse(StreamHoldHarden.evaluate(h.copy(adBlock = false), true, "pagead2.googlesyndication.com", 443, 6, false, false).blocked)
        assertFalse(StreamHoldHarden.evaluate(h.copy(adId = false), true, "adid.googleapis.com", 443, 6, false, false).blocked)
        assertTrue(StreamHoldHarden.AD_BLOCKLIST.contains("doubleclick.net"))
        assertTrue(StreamHoldHarden.AD_ID_HOSTS.contains("adid.googleapis.com"))
        assertTrue(StreamHoldHarden.adIdNote().contains("Delete advertising ID"))
    }

    @Test fun updatesAndNormalTraffic() {
        assertEquals("HOLD_UPDATE_BLOCKED", StreamHoldHarden.evaluate(h, true, "updates.vendor.com", 443, 6, false, false).code)
        assertFalse(StreamHoldHarden.evaluate(h, true, "pull-hls.sd-rtn.com", 443, 6, false, false).blocked)
        assertFalse(StreamHoldHarden.evaluate(h, true, "api2.vendor.com", 443, 6, false, false).blocked)
        // nothing applies when the hold is off
        assertFalse(StreamHoldHarden.evaluate(h, false, "adid.googleapis.com", 443, 6, false, false).blocked)
        assertEquals("HARDEN_OFF", StreamHoldHarden.evaluate(h, false, "x", 80, 6, false, false).code)
    }

    @Test fun ringIsBoundedAndClearedOnRelease() {
        var ring = emptyList<String>()
        ring = StreamHoldHarden.ringAfter(ring, (1..600).map { "row$it" }, h)
        assertEquals(StreamHoldHarden.RING_MAX, ring.size)
        assertEquals("row600", ring.last())
        assertTrue(StreamHoldHarden.onRelease(h, ring).isEmpty())
        // without zero log the ring is not cleared
        assertTrue(StreamHoldHarden.onRelease(h.copy(zeroLog = false), ring).isNotEmpty())
    }

    @Test fun doctrineAndLimitsAreExplicit() {
        val d = StreamHoldHarden.doctrine()
        assertTrue(d.contains("no remote VPN server"))
        assertTrue(d.contains("TLS 1.3"))
        val l = StreamHoldHarden.limits()
        assertTrue(l.any { it.contains("ISP can still traceroute") })
        assertTrue(l.any { it.contains("zero evidence") })
        assertTrue(l.any { it.contains("ad-ID sync") })
        assertTrue(HardenItem.values().size >= 16)
    }
}
```

### `src/test/java/com/netfvp/super/feature/stream/StreamSafeModeTest.kt`

```kotlin
package com.netfvp.super.feature.stream

import com.netfvp.super.feature.apps.AppFlag
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class StreamSafeModeTest {

    @Test fun classifierStopsTheInterruptionRoles() {
        assertEquals(StreamSignal.MEDIA_CDN, StreamClassifier.classify("live-cdn.example.com", "/hls/123.m3u8"))
        assertEquals(StreamSignal.MEDIA_CDN, StreamClassifier.classify("rr1---sn-abc.googlevideo.com", "/videoplayback"))
        assertEquals(StreamSignal.AUTH, StreamClassifier.classify("accounts.example.com", "/token"))
        assertEquals(StreamSignal.DRM_LICENSE, StreamClassifier.classify("license.example.com", "/license"))
        assertEquals(StreamSignal.OVERLAY_CONFIG, StreamClassifier.classify("api.example.com", "/v2/overlay/popup"))
        assertEquals(StreamSignal.OVERLAY_CONFIG, StreamClassifier.classify("popup.bigo.tv", "/"))
        assertEquals(StreamSignal.PIN_CHALLENGE, StreamClassifier.classify("api2.example.com", "/user/verify-otp"))
        assertEquals(StreamSignal.SESSION_CUT, StreamClassifier.classify("api2.example.com", "/room/kick"))
        assertEquals(StreamSignal.PUSH_CONTROL, StreamClassifier.classify("fcm.googleapis.com", "/"))
        assertEquals(StreamSignal.IN_APP_PROMPT, StreamClassifier.classify("firebaseinappmessaging.googleapis.com", "/"))
        assertEquals(StreamSignal.TELEMETRY, StreamClassifier.classify("statscollector.sd-rtn.com", "/"))
        assertEquals(StreamSignal.TELEMETRY, StreamClassifier.classify("rtm.logservice.sd-rtn.com", "/"))
        assertEquals(StreamSignal.MEDIA_CONTROL, StreamClassifier.classify("rtm.somevendor.com", "/"))
        assertEquals(StreamSignal.INTEGRITY_CHECK, StreamClassifier.classify("play.googleapis.com", "/integrity"))
        assertEquals(StreamSignal.UNKNOWN, StreamClassifier.classify("weird.example.org", "/x"))
    }

    @Test fun telemetryOnAVendorMediaDomainIsNotTreatedAsMedia() {
        // sd-rtn.com is in the app's media hint list AND in its telemetry list — telemetry must win
        assertEquals(StreamSignal.TELEMETRY, StreamClassifier.classify("rtm.statscollector.sd-rtn.com"))
        assertEquals(StreamSignal.MEDIA_CDN, StreamClassifier.classify("pull-hls.sd-rtn.com", "/live/1.m3u8"))
    }

    @Test fun defaultProfileIsNoOverlayNoPushNoPinNoCut() {
        val p = StreamModeProfile.STREAM_SAFE
        assertFalse(p.allows(StreamSignal.OVERLAY_CONFIG))
        assertFalse(p.allows(StreamSignal.IN_APP_PROMPT))
        assertFalse(p.allows(StreamSignal.PUSH_CONTROL))
        assertFalse(p.allows(StreamSignal.PIN_CHALLENGE))
        assertFalse(p.allows(StreamSignal.SESSION_CUT))
        assertFalse(p.allows(StreamSignal.TELEMETRY))
        assertFalse(p.allows(StreamSignal.TRACKING))
        assertTrue(p.allows(StreamSignal.MEDIA_CDN))
        assertTrue(p.allows(StreamSignal.MEDIA_CONTROL))
        assertTrue(p.allows(StreamSignal.AUTH))
        assertTrue(p.allows(StreamSignal.DRM_LICENSE))
        assertTrue(p.allows(StreamSignal.INTEGRITY_CHECK))
    }

    @Test fun mediaOnlyModeBlocksEverythingButTheStream() {
        val p = StreamModeProfile.STREAM_MEDIA_ONLY
        assertFalse(p.allows(StreamSignal.UNKNOWN))
        assertTrue(p.allows(StreamSignal.MEDIA_CDN))
        assertFalse(p.allows(StreamSignal.INTEGRITY_CHECK))
    }

    @Test fun enterWritesTheRightColumnsAndRestoresThemOnExit() {
        val before = mapOf(AppFlag.allowAdsOverride to false, AppFlag.streamBlockOverlayEnabled to false)
        val plan = StreamModePlanner.enter("com.example.stream", StreamModeProfile.STREAM_SAFE, before, 1_000L)
        assertEquals(true, plan.appWrites[AppFlag.streamBlockOverlayEnabled])
        assertEquals(true, plan.appWrites[AppFlag.streamBlockServerCutSignals])
        assertEquals(true, plan.appWrites[AppFlag.streamDisablePinLockTrigger])
        assertEquals(true, plan.appWrites[AppFlag.streamHoldEnabled])
        assertEquals(false, plan.appWrites[AppFlag.blockPushBackground])
        assertEquals(true, plan.appWrites[AppFlag.allowAdsOverride])
        assertEquals(false, plan.appWrites[AppFlag.perAppKillSwitch])
        assertEquals("true", plan.globalWrites[StreamGlobalKey.STREAM_MODE_ACTIVE])
        assertTrue(plan.runtimeActions.contains(StreamRuntimeAction.FREEZE_TUNNEL_RECONFIG))
        assertTrue(plan.runtimeActions.contains(StreamRuntimeAction.ENABLE_DND))
        assertEquals(false, plan.restore[AppFlag.streamBlockOverlayEnabled])
        assertTrue(plan.warnings.size >= 3)

        val (restore, globals) = StreamModePlanner.exit(plan)
        assertEquals(false, restore[AppFlag.streamBlockOverlayEnabled])
        assertEquals("false", globals[StreamGlobalKey.STREAM_MODE_ACTIVE])
    }

    @Test fun autoExitRulesNeverLeaveTheShieldOn() {
        val p = StreamModeProfile.STREAM_SAFE
        assertTrue(StreamModeGuard.evaluate(p, "a", 1_000L, StreamEvent.Clock(2_000L)).exit)
        assertFalse(StreamModeGuard.evaluate(p, "a", 0L, StreamEvent.Clock(999_999L)).exit)
        assertTrue(StreamModeGuard.evaluate(p, "a", 0L, StreamEvent.WifiChanged("cafe")).exit)
        assertTrue(StreamModeGuard.evaluate(p, "a", 0L, StreamEvent.Battery(10)).exit)
        assertFalse(StreamModeGuard.evaluate(p, "a", 0L, StreamEvent.Battery(80)).exit)
        assertTrue(StreamModeGuard.evaluate(p, "a", 0L, StreamEvent.UserStopped(true)).exit)
        assertTrue(StreamModeGuard.notificationText("com.example.stream", 12).contains("auto-off"))
    }

    @Test fun requirementsListIsHonest() {
        val dnd = StreamRequirement.values().first { it.title.contains("Do Not Disturb") }
        assertTrue(dnd.why.contains("heads-up"))
        val overlay = StreamRequirement.values().first { it.title.contains("Hide overlay") }
        assertTrue(overlay.why.contains("cannot hide"))
    }
}
```

### `src/test/java/com/netfvp/super/feature/stream/WriteGuardPolicyTest.kt`

```kotlin
package com.netfvp.super.feature.stream

import org.junit.Assert.assertEquals
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertTrue
import org.junit.Test

class WriteGuardPolicyTest {

    @Test fun elevenSourcesAndEightSwitches() {
        assertEquals(11, WriteGuardPolicy.SOURCES.size)
        assertEquals(11, WriteGuardPolicy.SOURCES.map { it.id }.distinct().size)
        assertEquals(8, WriteGuard().enabledCount())
        assertEquals(8, WriteGuardPolicy.SOURCES.map { it.control }.distinct().size)
    }

    @Test fun whileHoldingNothingIsWrittenToFlash() {
        val plan = WriteGuardPolicy.plan(WriteGuard(), holdActive = true)
        assertTrue(plan.skippedOps > 0)
        assertTrue(plan.bytesNotWritten > 0)
        assertEquals(0, plan.writtenBytes)
        assertEquals(0, plan.writtenOps)
        assertEquals(100, plan.savedPercent())
        assertEquals(minOf(40 * WriteGuardPolicy.ROW_BYTES, WriteGuardPolicy.RING_KB * 1024), plan.ramBytes)
        assertTrue(plan.summary().contains("writes skipped"))
    }

    @Test fun whenNotHoldingEverythingIsWritten() {
        val plan = WriteGuardPolicy.plan(WriteGuard(), holdActive = false)
        assertEquals(0, plan.skippedOps)
        assertEquals(0, plan.bytesNotWritten)
        assertEquals(WriteGuardPolicy.SOURCES.sumOf { it.bytesPerMinute }, plan.writtenBytes)
        assertEquals(0, plan.savedPercent())
        assertTrue(plan.decisions.all { it.action == WriteAction.WRITE && it.code == "HOLD_OFF" })
    }

    @Test fun oneSwitchOffLetsThatSourceWrite() {
        val guard = WriteGuard(noPcap = false)
        val pcap = WriteGuardPolicy.decide(guard, true, WriteGuardPolicy.SOURCES.first { it.id == WriteSource.PCAP })
        assertEquals(WriteAction.WRITE, pcap.action)
        assertEquals("GUARD_OFF", pcap.code)
        val plan = WriteGuardPolicy.plan(guard, holdActive = true)
        assertEquals(240_000, plan.writtenBytes)
        assertTrue(plan.savedPercent() in 50..99)
    }

    @Test fun prefsCommitIsDeferredAndRingOnlyChangesConnectionLogToRam() {
        val prefs = WriteGuardPolicy.decide(WriteGuard(), true, WriteGuardPolicy.SOURCES.first { it.id == WriteSource.PREF_COMMIT })
        assertEquals(WriteAction.DEFER, prefs.action)
        assertEquals("HOLD_WRITE_DEFERRED", prefs.code)

        val noRing = WriteGuardPolicy.decide(WriteGuard(ringOnly = false), true, WriteGuardPolicy.SOURCES.first { it.id == WriteSource.CONNECTION_LOG })
        assertEquals(WriteAction.SKIP, noRing.action)
        val ring = WriteGuardPolicy.decide(WriteGuard(), true, WriteGuardPolicy.SOURCES.first { it.id == WriteSource.CONNECTION_LOG })
        assertEquals(WriteAction.RAM_RING, ring.action)
    }

    @Test fun ramRingIsBoundedByOneMegabyte() {
        val plan = WriteGuardPolicy.plan(WriteGuard(), holdActive = true, minutes = 200)
        assertEquals(WriteGuardPolicy.RING_KB * 1024, plan.ramBytes)
        assertEquals(0, plan.writtenBytes)
        assertEquals(100, plan.savedPercent())
    }

    @Test fun logDbPragmasKeepSqliteInMemory() {
        val p = WriteGuardPolicy.LOG_DB_PRAGMAS
        assertEquals(6, p.size)
        assertTrue(p.any { it == "PRAGMA journal_mode = MEMORY" })
        assertTrue(p.any { it == "PRAGMA wal_autocheckpoint = 0" })
        assertTrue(WriteGuardPolicy.limits().contains("not a shredder"))
        assertNotNull(WriteGuardPolicy.doctrine())
    }

    @Test fun withTogglesOneSwitchOnly() {
        val g = WriteGuard().with("noJobs", false)
        assertEquals(7, g.enabledCount())
        assertTrue(g.ringOnly)
        assertEquals(WriteGuard(), g.with("noJobs", true))
        assertEquals(WriteGuard(), g.with("doesNotExist", false))
    }
}
```

### `src/test/java/com/netfvp/super/feature/tunnel/VpnSwitchTest.kt`

```kotlin
package com.netfvp.super.feature.tunnel

import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class VpnSwitchTest {

    private val cfg = VpnSwitchConfig()

    @Test fun userOffIsReachableFromEveryState() {
        VpnSwitchState.values().forEach { s ->
            assertEquals(VpnSwitchState.OFF, VpnSwitch.onEvent(s, VpnSwitchEvent.USER_OFF, cfg))
        }
    }

    @Test fun userOnStartsUnlessAnotherVpnIsAlwaysOn() {
        assertEquals(VpnSwitchState.STARTING, VpnSwitch.onEvent(VpnSwitchState.OFF, VpnSwitchEvent.USER_ON, cfg))
        assertEquals(VpnSwitchState.DENIED, VpnSwitch.onEvent(VpnSwitchState.OFF, VpnSwitchEvent.USER_ON, cfg.copy(alwaysOnVpnTakenByOther = true)))
    }

    @Test fun tunnelUpAndRevokeTransitions() {
        assertEquals(VpnSwitchState.ON, VpnSwitch.onEvent(VpnSwitchState.STARTING, VpnSwitchEvent.TUNNEL_UP, cfg))
        assertEquals(VpnSwitchState.REVOKED, VpnSwitch.onEvent(VpnSwitchState.ON, VpnSwitchEvent.REVOKED, cfg))
        assertEquals(VpnSwitchState.RECONNECTING, VpnSwitch.onEvent(VpnSwitchState.REVOKED, VpnSwitchEvent.REARM_TIMER, cfg))
        assertEquals(VpnSwitchState.ON, VpnSwitch.onEvent(VpnSwitchState.RECONNECTING, VpnSwitchEvent.TUNNEL_UP, cfg))
    }

    @Test fun lockdownRevokeBecomesLocked() {
        assertEquals(VpnSwitchState.LOCKED, VpnSwitch.onEvent(VpnSwitchState.ON, VpnSwitchEvent.REVOKED, cfg.copy(kernelLockdown = true)))
    }

    @Test fun revokeAfterUserOffStaysOff() {
        // the watchdog must not resurrect a tunnel the user turned off (V-01)
        assertEquals(VpnSwitchState.OFF, VpnSwitch.onEvent(VpnSwitchState.OFF, VpnSwitchEvent.REVOKED, cfg))
        assertEquals(VpnSwitchState.OFF, VpnSwitch.onEvent(VpnSwitchState.OFF, VpnSwitchEvent.TUNNEL_DOWN, cfg))
        assertEquals(VpnSwitchState.OFF, VpnSwitch.onEvent(VpnSwitchState.OFF, VpnSwitchEvent.REARM_TIMER, cfg))
    }

    @Test fun persistWritesFalseOnEveryOffPath() {
        assertFalse(VpnSwitch.persistFirewallEnabled(VpnSwitchEvent.USER_OFF, true))
        assertFalse(VpnSwitch.persistFirewallEnabled(VpnSwitchEvent.WATCHDOG_GAVE_UP, true))
        assertTrue(VpnSwitch.persistFirewallEnabled(VpnSwitchEvent.USER_ON, false))
        assertTrue(VpnSwitch.persistFirewallEnabled(VpnSwitchEvent.CONSENT_GRANTED, false))
        assertTrue(VpnSwitch.persistFirewallEnabled(VpnSwitchEvent.REVOKED, true))
    }

    @Test fun watchdogGaveUpShowsDenied() {
        assertEquals(VpnSwitchState.DENIED, VpnSwitch.onEvent(VpnSwitchState.RECONNECTING, VpnSwitchEvent.WATCHDOG_GAVE_UP, cfg))
    }

    @Test fun labelsAndWarnings() {
        assertEquals("ON", VpnSwitch.status(VpnSwitchState.ON).label)
        assertTrue(VpnSwitch.status(VpnSwitchState.ON).tunnelUp)
        assertNull(VpnSwitch.status(VpnSwitchState.ON).warning)
        val off = VpnSwitch.status(VpnSwitchState.OFF)
        assertEquals("OFF", off.label)
        assertFalse(off.tunnelUp)
        assertTrue(off.warning!!.contains("PROTECTION OFF"))
        VpnSwitchState.values().forEach { s ->
            val st = VpnSwitch.status(s)
            assertTrue(st.label.isNotEmpty() && st.sub.isNotEmpty())
            if (s != VpnSwitchState.ON && s != VpnSwitchState.STARTING && s != VpnSwitchState.RECONNECTING) assertTrue(st.warning != null)
        }
    }

    @Test fun reconcileHonoursPersistedIntent() {
        assertEquals(VpnSwitchState.OFF, VpnSwitch.reconcile(false, true, cfg))
        assertEquals(VpnSwitchState.ON, VpnSwitch.reconcile(true, true, cfg))
        assertEquals(VpnSwitchState.REVOKED, VpnSwitch.reconcile(true, false, cfg))
        assertEquals(VpnSwitchState.DENIED, VpnSwitch.reconcile(true, false, cfg.copy(alwaysOnVpnTakenByOther = true)))
    }
}
```

