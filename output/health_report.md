# IP Blacklist Aggregator - Health Report

**Date:** 2026-12-01T02:10:29.680191+00:00
**Duration:** 187.67s
**Successful:** 16/19
**Fresh Fetches:** 16
**Sources Using Cache:** 1

## Cache Usage

Cache reuse is separated from a fresh successful fetch. Duration includes requests, retries, and waits.

| Source | Reason | Cache Observed At (UTC) | Cache Age at Run Start | Fetch Duration |
|--------|--------|-------------------------|------------------------|----------------|
| SGB (Turkiye) | Fetch failed: ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7cd7fafb6710&gt;, 'Connection to siberguve | 2026-11-30T01:26:32.826360+00:00 | 24h 43m 56s | 186.43s |

## Failed Sources This Run

| Source | Error | Cached |
|--------|------|--------|
| SGB (Turkiye) | ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7cd7fafb6710&gt;, 'Connection to siberguvenlik.gov.tr timed out. (connect timeout=60)')) | 10,000 IPs from cache |

## Deduplication & Source Overlap

| Metric | Value |
|--------|-------|
| Unique to single source | 48,609 |
| Found in multiple sources | 41,652 |
| Max source overlap | 8 |
| Avg sources per IP | 1.85 |

### Per-Source Contribution

| Source | Unique | Shared | Unique % |
|--------|--------|--------|----------|
| RTBH (Turkiye) | 22,441 | 20,330 | 52.5% |
| Stamparm IPsum | 9,988 | 28,157 | 26.2% |
| SGB (Turkiye) | 9,728 | 272 | 97.3% |
| CINS Army | 3,860 | 11,140 | 25.7% |
| Spamhaus DROP | 1,726 | 0 | 100.0% |
| Tor Exit Nodes | 386 | 877 | 30.6% |
| GreenSnow | 285 | 2,529 | 10.1% |
| Spamhaus DROPv6 | 90 | 0 | 100.0% |
| BinaryDefense | 68 | 395 | 14.7% |
| Blocklist.de (all) | 17 | 22,817 | 0.1% |
| Emerging Threats | 13 | 573 | 2.2% |
| Blocklist.de (strongips) | 7 | 274 | 2.5% |
| Blocklist.de (ssh) | 0 | 4,389 | 0.0% |
| Blocklist.de (mail) | 0 | 13,902 | 0.0% |
| Blocklist.de (apache) | 0 | 9,739 | 0.0% |
| Blocklist.de (bots) | 0 | 2,378 | 0.0% |
| Blocklist.de (bruteforcelogin) | 0 | 932 | 0.0% |
| AbuseIPDB | 0 | 0 | N/A |
| AlienVault OTX | 0 | 0 | N/A |

### Top Source Pair Overlaps

| Pair | Shared IPs |
|------|-----------|
| Stamparm IPsum & RTBH (Turkiye) | 17,432 |
| Blocklist.de (all) & Blocklist.de (mail) | 13,902 |
| CINS Army & Stamparm IPsum | 10,957 |
| Blocklist.de (all) & Stamparm IPsum | 10,119 |
| Blocklist.de (all) & RTBH (Turkiye) | 10,103 |
| Blocklist.de (all) & Blocklist.de (apache) | 9,739 |
| Blocklist.de (mail) & Blocklist.de (apache) | 7,711 |
| Blocklist.de (mail) & RTBH (Turkiye) | 4,767 |
| Blocklist.de (all) & Blocklist.de (ssh) | 4,389 |
| Blocklist.de (mail) & Stamparm IPsum | 4,202 |

## Consecutively Failing Sources

| Source | Failures | Last Failure | Reason |
|--------|----------|-------------|--------|
| SGB (Turkiye) | 2 | 2026-12-01 | ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7cd7fafb6710&gt;, 'Connection to siberguvenlik.gov.tr ti |

## All Sources

| Source | IPs | Status | Fetch Duration | Details |
|--------|-----|--------|----------------|---------|
| RTBH (Turkiye) | 42,771 | OK | 1.96s | Fresh fetch |
| Stamparm IPsum | 38,145 | OK | 1.06s | Fresh fetch |
| Blocklist.de (all) | 22,834 | OK | 0.59s | Fresh fetch |
| CINS Army | 15,000 | OK | 0.71s | Fresh fetch |
| Blocklist.de (mail) | 13,902 | OK | 0.77s | Fresh fetch |
| SGB (Turkiye) | 10,000 | CACHED | 186.43s | Fetch failed: ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7cd7fafb6710&gt;, 'Connection to siberguve |
| Blocklist.de (apache) | 9,739 | OK | 0.33s | Fresh fetch |
| Blocklist.de (ssh) | 4,389 | OK | 0.14s | Fresh fetch |
| GreenSnow | 2,814 | OK | 1.06s | Fresh fetch |
| Blocklist.de (bots) | 2,378 | OK | 0.15s | Fresh fetch |
| Spamhaus DROP | 1,726 | OK | 0.13s | Fresh fetch |
| Tor Exit Nodes | 1,263 | OK | 0.63s | Fresh fetch |
| Blocklist.de (bruteforcelogin) | 932 | OK | 0.13s | Fresh fetch |
| Emerging Threats | 586 | OK | 0.45s | Fresh fetch |
| BinaryDefense | 463 | OK | 0.66s | Fresh fetch |
| Blocklist.de (strongips) | 281 | OK | 0.10s | Fresh fetch |
| Spamhaus DROPv6 | 90 | OK | 0.11s | Fresh fetch |
| AbuseIPDB | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
| AlienVault OTX | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
