# IP Blacklist Aggregator - Health Report

**Date:** 2026-11-30T11:38:53.679757+00:00
**Duration:** 187.59s
**Successful:** 16/19
**Fresh Fetches:** 16
**Sources Using Cache:** 1

## Cache Usage

Cache reuse is separated from a fresh successful fetch. Duration includes requests, retries, and waits.

| Source | Reason | Cache Observed At (UTC) | Cache Age at Run Start | Fetch Duration |
|--------|--------|-------------------------|------------------------|----------------|
| SGB (Turkiye) | Fetch failed: ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7a8b7ac151d0&gt;, 'Connection to siberguve | 2026-11-30T01:26:32.826360+00:00 | 10h 12m 20s | 186.44s |

## Failed Sources This Run

| Source | Error | Cached |
|--------|------|--------|
| SGB (Turkiye) | ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7a8b7ac151d0&gt;, 'Connection to siberguvenlik.gov.tr timed out. (connect timeout=60)')) | 10,000 IPs from cache |

## Deduplication & Source Overlap

| Metric | Value |
|--------|-------|
| Unique to single source | 52,108 |
| Found in multiple sources | 40,433 |
| Max source overlap | 8 |
| Avg sources per IP | 1.79 |

### Per-Source Contribution

| Source | Unique | Shared | Unique % |
|--------|--------|--------|----------|
| RTBH (Turkiye) | 23,096 | 20,102 | 53.5% |
| Stamparm IPsum | 11,537 | 26,839 | 30.1% |
| SGB (Turkiye) | 9,728 | 272 | 97.3% |
| CINS Army | 5,102 | 9,898 | 34.0% |
| Spamhaus DROP | 1,725 | 0 | 100.0% |
| Tor Exit Nodes | 383 | 874 | 30.5% |
| GreenSnow | 305 | 1,446 | 17.4% |
| BinaryDefense | 95 | 834 | 10.2% |
| Spamhaus DROPv6 | 90 | 0 | 100.0% |
| Blocklist.de (all) | 26 | 22,090 | 0.1% |
| Emerging Threats | 16 | 561 | 2.8% |
| Blocklist.de (strongips) | 5 | 274 | 1.8% |
| Blocklist.de (ssh) | 0 | 4,232 | 0.0% |
| Blocklist.de (mail) | 0 | 13,892 | 0.0% |
| Blocklist.de (apache) | 0 | 9,465 | 0.0% |
| Blocklist.de (bots) | 0 | 2,109 | 0.0% |
| Blocklist.de (bruteforcelogin) | 0 | 940 | 0.0% |
| AbuseIPDB | 0 | 0 | N/A |
| AlienVault OTX | 0 | 0 | N/A |

### Top Source Pair Overlaps

| Pair | Shared IPs |
|------|-----------|
| Stamparm IPsum & RTBH (Turkiye) | 17,396 |
| Blocklist.de (all) & Blocklist.de (mail) | 13,882 |
| CINS Army & Stamparm IPsum | 9,500 |
| Blocklist.de (all) & Blocklist.de (apache) | 9,465 |
| Blocklist.de (all) & RTBH (Turkiye) | 9,382 |
| Blocklist.de (all) & Stamparm IPsum | 9,256 |
| Blocklist.de (mail) & Blocklist.de (apache) | 7,711 |
| Blocklist.de (mail) & RTBH (Turkiye) | 4,696 |
| Blocklist.de (mail) & Stamparm IPsum | 4,249 |
| Blocklist.de (all) & Blocklist.de (ssh) | 4,232 |

## Consecutively Failing Sources

| Source | Failures | Last Failure | Reason |
|--------|----------|-------------|--------|
| SGB (Turkiye) | 1 | 2026-11-30 | ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7a8b7ac151d0&gt;, 'Connection to siberguvenlik.gov.tr ti |

## All Sources

| Source | IPs | Status | Fetch Duration | Details |
|--------|-----|--------|----------------|---------|
| RTBH (Turkiye) | 43,198 | OK | 1.36s | Fresh fetch |
| Stamparm IPsum | 38,376 | OK | 1.09s | Fresh fetch |
| Blocklist.de (all) | 22,116 | OK | 0.79s | Fresh fetch |
| CINS Army | 15,000 | OK | 0.66s | Fresh fetch |
| Blocklist.de (mail) | 13,892 | OK | 0.58s | Fresh fetch |
| SGB (Turkiye) | 10,000 | CACHED | 186.44s | Fetch failed: ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x7a8b7ac151d0&gt;, 'Connection to siberguve |
| Blocklist.de (apache) | 9,465 | OK | 0.31s | Fresh fetch |
| Blocklist.de (ssh) | 4,232 | OK | 0.20s | Fresh fetch |
| Blocklist.de (bots) | 2,109 | OK | 0.08s | Fresh fetch |
| GreenSnow | 1,751 | OK | 0.54s | Fresh fetch |
| Spamhaus DROP | 1,725 | OK | 0.09s | Fresh fetch |
| Tor Exit Nodes | 1,257 | OK | 0.57s | Fresh fetch |
| Blocklist.de (bruteforcelogin) | 940 | OK | 0.09s | Fresh fetch |
| BinaryDefense | 929 | OK | 0.23s | Fresh fetch |
| Emerging Threats | 577 | OK | 0.16s | Fresh fetch |
| Blocklist.de (strongips) | 279 | OK | 0.06s | Fresh fetch |
| Spamhaus DROPv6 | 90 | OK | 0.07s | Fresh fetch |
| AbuseIPDB | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
| AlienVault OTX | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
