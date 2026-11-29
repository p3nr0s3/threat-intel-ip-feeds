# IP Blacklist Aggregator - Health Report

**Date:** 2026-11-29T19:15:36.498921+00:00
**Duration:** 8.25s
**Successful:** 16/19
**Fresh Fetches:** 16
**Sources Using Cache:** 1

## Cache Usage

Cache reuse is separated from a fresh successful fetch. Duration includes requests, retries, and waits.

| Source | Reason | Cache Observed At (UTC) | Cache Age at Run Start | Fetch Duration |
|--------|--------|-------------------------|------------------------|----------------|
| GreenSnow | Fetch failed: HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe | 2026-11-29T10:27:39.701289+00:00 | 8h 47m 56s | 7.04s |

## Failed Sources This Run

| Source | Error | Cached |
|--------|------|--------|
| GreenSnow | HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe | 2,868 IPs from cache |

## Deduplication & Source Overlap

| Metric | Value |
|--------|-------|
| Unique to single source | 56,266 |
| Found in multiple sources | 39,571 |
| Max source overlap | 8 |
| Avg sources per IP | 1.75 |

### Per-Source Contribution

| Source | Unique | Shared | Unique % |
|--------|--------|--------|----------|
| RTBH (Turkiye) | 24,519 | 20,035 | 55.0% |
| Stamparm IPsum | 12,493 | 26,303 | 32.2% |
| SGB (Turkiye) | 9,732 | 268 | 97.3% |
| CINS Army | 6,881 | 8,119 | 45.9% |
| Spamhaus DROP | 1,726 | 0 | 100.0% |
| Tor Exit Nodes | 408 | 852 | 32.4% |
| GreenSnow | 322 | 2,546 | 11.2% |
| Spamhaus DROPv6 | 90 | 0 | 100.0% |
| BinaryDefense | 48 | 461 | 9.4% |
| Blocklist.de (all) | 21 | 21,633 | 0.1% |
| Emerging Threats | 17 | 560 | 2.9% |
| Blocklist.de (strongips) | 8 | 272 | 2.9% |
| Blocklist.de (bruteforcelogin) | 1 | 848 | 0.1% |
| Blocklist.de (ssh) | 0 | 4,229 | 0.0% |
| Blocklist.de (mail) | 0 | 13,939 | 0.0% |
| Blocklist.de (apache) | 0 | 9,370 | 0.0% |
| Blocklist.de (bots) | 0 | 1,653 | 0.0% |
| AbuseIPDB | 0 | 0 | N/A |
| AlienVault OTX | 0 | 0 | N/A |

### Top Source Pair Overlaps

| Pair | Shared IPs |
|------|-----------|
| Stamparm IPsum & RTBH (Turkiye) | 17,668 |
| Blocklist.de (all) & Blocklist.de (mail) | 13,939 |
| Blocklist.de (all) & Blocklist.de (apache) | 9,370 |
| Blocklist.de (all) & Stamparm IPsum | 9,281 |
| Blocklist.de (all) & RTBH (Turkiye) | 8,642 |
| CINS Army & Stamparm IPsum | 7,751 |
| Blocklist.de (mail) & Blocklist.de (apache) | 7,711 |
| Blocklist.de (mail) & RTBH (Turkiye) | 4,570 |
| Blocklist.de (mail) & Stamparm IPsum | 4,263 |
| Blocklist.de (all) & Blocklist.de (ssh) | 4,229 |

## Consecutively Failing Sources

| Source | Failures | Last Failure | Reason |
|--------|----------|-------------|--------|
| GreenSnow | 1 | 2026-11-29 | HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe |

## All Sources

| Source | IPs | Status | Fetch Duration | Details |
|--------|-----|--------|----------------|---------|
| RTBH (Turkiye) | 44,554 | OK | 1.74s | Fresh fetch |
| Stamparm IPsum | 38,796 | OK | 1.04s | Fresh fetch |
| Blocklist.de (all) | 21,654 | OK | 0.76s | Fresh fetch |
| CINS Army | 15,000 | OK | 0.75s | Fresh fetch |
| Blocklist.de (mail) | 13,939 | OK | 0.38s | Fresh fetch |
| SGB (Turkiye) | 10,000 | OK | 5.68s | Fresh fetch |
| Blocklist.de (apache) | 9,370 | OK | 0.38s | Fresh fetch |
| Blocklist.de (ssh) | 4,229 | OK | 0.13s | Fresh fetch |
| GreenSnow | 2,868 | CACHED | 7.04s | Fetch failed: HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe |
| Spamhaus DROP | 1,726 | OK | 0.14s | Fresh fetch |
| Blocklist.de (bots) | 1,653 | OK | 0.13s | Fresh fetch |
| Tor Exit Nodes | 1,260 | OK | 0.53s | Fresh fetch |
| Blocklist.de (bruteforcelogin) | 849 | OK | 0.13s | Fresh fetch |
| Emerging Threats | 577 | OK | 0.14s | Fresh fetch |
| BinaryDefense | 509 | OK | 0.33s | Fresh fetch |
| Blocklist.de (strongips) | 280 | OK | 0.09s | Fresh fetch |
| Spamhaus DROPv6 | 90 | OK | 0.10s | Fresh fetch |
| AbuseIPDB | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
| AlienVault OTX | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
