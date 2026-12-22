# IP Blacklist Aggregator - Health Report

**Date:** 2026-12-22T08:57:00.975916+00:00
**Duration:** 11.14s
**Successful:** 16/19
**Fresh Fetches:** 16
**Sources Using Cache:** 1

## Cache Usage

Cache reuse is separated from a fresh successful fetch. Duration includes requests, retries, and waits.

| Source | Reason | Cache Observed At (UTC) | Cache Age at Run Start | Fetch Duration |
|--------|--------|-------------------------|------------------------|----------------|
| GreenSnow | Fetch failed: HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe | 2026-12-22T01:27:57.868027+00:00 | 7h 29m 3s | 8.50s |

## Failed Sources This Run

| Source | Error | Cached |
|--------|------|--------|
| GreenSnow | HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe | 2,436 IPs from cache |

## Deduplication & Source Overlap

| Metric | Value |
|--------|-------|
| Unique to single source | 53,361 |
| Found in multiple sources | 50,779 |
| Max source overlap | 7 |
| Avg sources per IP | 1.89 |

### Per-Source Contribution

| Source | Unique | Shared | Unique % |
|--------|--------|--------|----------|
| RTBH (Turkiye) | 24,383 | 23,863 | 50.5% |
| Stamparm IPsum | 11,804 | 33,769 | 25.9% |
| SGB (Turkiye) | 9,711 | 289 | 97.1% |
| CINS Army | 3,965 | 11,035 | 26.4% |
| Spamhaus DROP | 1,765 | 0 | 100.0% |
| BinaryDefense | 516 | 2,742 | 15.8% |
| Tor Exit Nodes | 428 | 924 | 31.7% |
| Blocklist.de (all) | 343 | 28,722 | 1.2% |
| GreenSnow | 339 | 2,097 | 13.9% |
| Spamhaus DROPv6 | 91 | 0 | 100.0% |
| Blocklist.de (strongips) | 12 | 266 | 4.3% |
| Emerging Threats | 4 | 1,831 | 0.2% |
| Blocklist.de (ssh) | 0 | 4,949 | 0.0% |
| Blocklist.de (mail) | 0 | 12,930 | 0.0% |
| Blocklist.de (apache) | 0 | 12,925 | 0.0% |
| Blocklist.de (bots) | 0 | 5,245 | 0.0% |
| Blocklist.de (bruteforcelogin) | 0 | 1,668 | 0.0% |
| AbuseIPDB | 0 | 0 | N/A |
| AlienVault OTX | 0 | 0 | N/A |

### Top Source Pair Overlaps

| Pair | Shared IPs |
|------|-----------|
| Stamparm IPsum & RTBH (Turkiye) | 19,630 |
| Blocklist.de (all) & Blocklist.de (mail) | 12,930 |
| Blocklist.de (all) & Blocklist.de (apache) | 12,925 |
| Blocklist.de (all) & Stamparm IPsum | 12,737 |
| Blocklist.de (all) & RTBH (Turkiye) | 11,014 |
| CINS Army & Stamparm IPsum | 10,719 |
| Blocklist.de (mail) & Blocklist.de (apache) | 7,711 |
| Blocklist.de (all) & Blocklist.de (bots) | 5,245 |
| Blocklist.de (all) & Blocklist.de (ssh) | 4,949 |
| Blocklist.de (ssh) & Stamparm IPsum | 4,531 |

## Consecutively Failing Sources

| Source | Failures | Last Failure | Reason |
|--------|----------|-------------|--------|
| GreenSnow | 1 | 2026-12-22 | HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe |

## All Sources

| Source | IPs | Status | Fetch Duration | Details |
|--------|-----|--------|----------------|---------|
| RTBH (Turkiye) | 48,246 | OK | 2.37s | Fresh fetch |
| Stamparm IPsum | 45,573 | OK | 1.77s | Fresh fetch |
| Blocklist.de (all) | 29,065 | OK | 1.54s | Fresh fetch |
| CINS Army | 15,000 | OK | 1.53s | Fresh fetch |
| Blocklist.de (mail) | 12,930 | OK | 1.39s | Fresh fetch |
| Blocklist.de (apache) | 12,925 | OK | 1.29s | Fresh fetch |
| SGB (Turkiye) | 10,000 | OK | 8.31s | Fresh fetch |
| Blocklist.de (bots) | 5,245 | OK | 1.14s | Fresh fetch |
| Blocklist.de (ssh) | 4,949 | OK | 0.92s | Fresh fetch |
| BinaryDefense | 3,258 | OK | 1.23s | Fresh fetch |
| GreenSnow | 2,436 | CACHED | 8.50s | Fetch failed: HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe |
| Emerging Threats | 1,835 | OK | 0.97s | Fresh fetch |
| Spamhaus DROP | 1,765 | OK | 0.38s | Fresh fetch |
| Blocklist.de (bruteforcelogin) | 1,668 | OK | 0.25s | Fresh fetch |
| Tor Exit Nodes | 1,352 | OK | 1.11s | Fresh fetch |
| Blocklist.de (strongips) | 278 | OK | 0.26s | Fresh fetch |
| Spamhaus DROPv6 | 91 | OK | 0.24s | Fresh fetch |
| AbuseIPDB | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
| AlienVault OTX | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
