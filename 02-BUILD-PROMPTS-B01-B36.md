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
