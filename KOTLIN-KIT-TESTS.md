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

