# IP Blacklist Aggregator - Health Report

**Date:** 2026-12-01T19:21:33.161306+00:00
**Duration:** 189.28s
**Successful:** 16/19
**Fresh Fetches:** 16
**Sources Using Cache:** 1

## Cache Usage

Cache reuse is separated from a fresh successful fetch. Duration includes requests, retries, and waits.

| Source | Reason | Cache Observed At (UTC) | Cache Age at Run Start | Fetch Duration |
|--------|--------|-------------------------|------------------------|----------------|
| SGB (Turkiye) | Fetch failed: ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x79f43c4896d0&gt;, 'Connection to siberguve | 2026-11-30T01:26:32.826360+00:00 | 41h 55m 0s | 187.50s |

## Failed Sources This Run

| Source | Error | Cached |
|--------|------|--------|
| SGB (Turkiye) | ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x79f43c4896d0&gt;, 'Connection to siberguvenlik.gov.tr timed out. (connect timeout=60)')) | 10,000 IPs from cache |

## Deduplication & Source Overlap

| Metric | Value |
|--------|-------|
| Unique to single source | 54,358 |
| Found in multiple sources | 42,381 |
| Max source overlap | 8 |
| Avg sources per IP | 1.77 |

### Per-Source Contribution

| Source | Unique | Shared | Unique % |
|--------|--------|--------|----------|
| RTBH (Turkiye) | 23,133 | 20,567 | 52.9% |
| Stamparm IPsum | 11,886 | 26,259 | 31.2% |
| SGB (Turkiye) | 9,727 | 273 | 97.3% |
| CINS Army | 6,785 | 8,215 | 45.2% |
| Spamhaus DROP | 1,755 | 0 | 100.0% |
| GreenSnow | 420 | 1,913 | 18.0% |
| Tor Exit Nodes | 391 | 877 | 30.8% |
| Spamhaus DROPv6 | 90 | 0 | 100.0% |
| Blocklist.de (all) | 84 | 24,593 | 0.3% |
| BinaryDefense | 67 | 396 | 14.5% |
| Emerging Threats | 13 | 573 | 2.2% |
| Blocklist.de (strongips) | 6 | 274 | 2.1% |
| Blocklist.de (ssh) | 1 | 4,463 | 0.0% |
| Blocklist.de (mail) | 0 | 14,832 | 0.0% |
| Blocklist.de (apache) | 0 | 9,945 | 0.0% |
| Blocklist.de (bots) | 0 | 2,960 | 0.0% |
| Blocklist.de (bruteforcelogin) | 0 | 1,050 | 0.0% |
| AbuseIPDB | 0 | 0 | N/A |
| AlienVault OTX | 0 | 0 | N/A |

### Top Source Pair Overlaps

| Pair | Shared IPs |
|------|-----------|
| Stamparm IPsum & RTBH (Turkiye) | 17,747 |
| Blocklist.de (all) & Blocklist.de (mail) | 14,832 |
| Blocklist.de (all) & Blocklist.de (apache) | 9,945 |
| Blocklist.de (all) & Stamparm IPsum | 9,356 |
| Blocklist.de (all) & RTBH (Turkiye) | 9,148 |
| CINS Army & Stamparm IPsum | 7,798 |
| Blocklist.de (mail) & Blocklist.de (apache) | 7,711 |
| Blocklist.de (all) & Blocklist.de (ssh) | 4,456 |
| Blocklist.de (mail) & RTBH (Turkiye) | 4,305 |
| Blocklist.de (ssh) & Stamparm IPsum | 3,816 |

## Consecutively Failing Sources

| Source | Failures | Last Failure | Reason |
|--------|----------|-------------|--------|
| SGB (Turkiye) | 3 | 2026-12-01 | ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x79f43c4896d0&gt;, 'Connection to siberguvenlik.gov.tr ti |

## All Sources

| Source | IPs | Status | Fetch Duration | Details |
|--------|-----|--------|----------------|---------|
| RTBH (Turkiye) | 43,700 | OK | 2.22s | Fresh fetch |
| Stamparm IPsum | 38,145 | OK | 2.20s | Fresh fetch |
| Blocklist.de (all) | 24,677 | OK | 1.40s | Fresh fetch |
| CINS Army | 15,000 | OK | 0.90s | Fresh fetch |
| Blocklist.de (mail) | 14,832 | OK | 1.27s | Fresh fetch |
| SGB (Turkiye) | 10,000 | CACHED | 187.50s | Fetch failed: ConnectTimeout: HTTPSConnectionPool(host='siberguvenlik.gov.tr', port=443): Max retries exceeded with url: /api/address/index?type=ip&amp;page=1&amp;per-page=9999 (Caused by ConnectTimeoutError(&lt;HTTPSConnection(host='siberguvenlik.gov.tr', port=443) at 0x79f43c4896d0&gt;, 'Connection to siberguve |
| Blocklist.de (apache) | 9,945 | OK | 0.93s | Fresh fetch |
| Blocklist.de (ssh) | 4,464 | OK | 0.36s | Fresh fetch |
| Blocklist.de (bots) | 2,960 | OK | 0.22s | Fresh fetch |
| GreenSnow | 2,333 | OK | 0.89s | Fresh fetch |
| Spamhaus DROP | 1,755 | OK | 0.10s | Fresh fetch |
| Tor Exit Nodes | 1,268 | OK | 0.64s | Fresh fetch |
| Blocklist.de (bruteforcelogin) | 1,050 | OK | 0.44s | Fresh fetch |
| Emerging Threats | 586 | OK | 0.33s | Fresh fetch |
| BinaryDefense | 463 | OK | 0.69s | Fresh fetch |
| Blocklist.de (strongips) | 280 | OK | 0.21s | Fresh fetch |
| Spamhaus DROPv6 | 90 | OK | 0.13s | Fresh fetch |
| AbuseIPDB | 0 | SKIPPED | 0.01s | API credentials not configured; fetch skipped |
| AlienVault OTX | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
