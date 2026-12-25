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
