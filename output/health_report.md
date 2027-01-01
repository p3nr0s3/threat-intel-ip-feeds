# IP Blacklist Aggregator - Health Report

**Date:** 2027-01-01T17:27:36.502709+00:00
**Duration:** 8.96s
**Successful:** 16/19
**Fresh Fetches:** 16
**Sources Using Cache:** 1

## Cache Usage

Cache reuse is separated from a fresh successful fetch. Duration includes requests, retries, and waits.

| Source | Reason | Cache Observed At (UTC) | Cache Age at Run Start | Fetch Duration |
|--------|--------|-------------------------|------------------------|----------------|
| GreenSnow | Fetch failed: HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe | 2027-01-01T08:24:23.155128+00:00 | 9h 3m 13s | 7.42s |

## Failed Sources This Run

| Source | Error | Cached |
|--------|------|--------|
| GreenSnow | HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe | 2,402 IPs from cache |

## Deduplication & Source Overlap

| Metric | Value |
|--------|-------|
| Unique to single source | 57,627 |
| Found in multiple sources | 45,526 |
| Max source overlap | 8 |
| Avg sources per IP | 1.78 |

### Per-Source Contribution

| Source | Unique | Shared | Unique % |
|--------|--------|--------|----------|
| RTBH (Turkiye) | 25,822 | 23,440 | 52.4% |
| Stamparm IPsum | 13,582 | 30,552 | 30.8% |
| SGB (Turkiye) | 9,672 | 328 | 96.7% |
| CINS Army | 5,199 | 9,801 | 34.7% |
| Spamhaus DROP | 1,766 | 0 | 100.0% |
| Emerging Threats | 416 | 1,556 | 21.1% |
| Tor Exit Nodes | 404 | 942 | 30.0% |
| GreenSnow | 381 | 2,021 | 15.9% |
| BinaryDefense | 154 | 674 | 18.6% |
| Blocklist.de (all) | 129 | 24,319 | 0.5% |
| Spamhaus DROPv6 | 91 | 0 | 100.0% |
| Blocklist.de (strongips) | 11 | 299 | 3.5% |
| Blocklist.de (ssh) | 0 | 5,116 | 0.0% |
| Blocklist.de (mail) | 0 | 12,957 | 0.0% |
| Blocklist.de (apache) | 0 | 10,342 | 0.0% |
| Blocklist.de (bots) | 0 | 2,566 | 0.0% |
| Blocklist.de (bruteforcelogin) | 0 | 854 | 0.0% |
| AbuseIPDB | 0 | 0 | N/A |
| AlienVault OTX | 0 | 0 | N/A |

### Top Source Pair Overlaps

| Pair | Shared IPs |
|------|-----------|
| Stamparm IPsum & RTBH (Turkiye) | 20,273 |
| Blocklist.de (all) & Blocklist.de (mail) | 12,957 |
| Blocklist.de (all) & Stamparm IPsum | 10,345 |
| Blocklist.de (all) & Blocklist.de (apache) | 10,342 |
| CINS Army & Stamparm IPsum | 9,495 |
| Blocklist.de (all) & RTBH (Turkiye) | 9,482 |
| Blocklist.de (mail) & Blocklist.de (apache) | 7,711 |
| Blocklist.de (all) & Blocklist.de (ssh) | 5,116 |
| Blocklist.de (ssh) & Stamparm IPsum | 4,310 |
| CINS Army & RTBH (Turkiye) | 4,016 |

## Consecutively Failing Sources

| Source | Failures | Last Failure | Reason |
|--------|----------|-------------|--------|
| GreenSnow | 1 | 2027-01-01 | HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe |

## All Sources

| Source | IPs | Status | Fetch Duration | Details |
|--------|-----|--------|----------------|---------|
| RTBH (Turkiye) | 49,262 | OK | 2.00s | Fresh fetch |
| Stamparm IPsum | 44,134 | OK | 1.26s | Fresh fetch |
| Blocklist.de (all) | 24,448 | OK | 1.01s | Fresh fetch |
| CINS Army | 15,000 | OK | 0.82s | Fresh fetch |
| Blocklist.de (mail) | 12,957 | OK | 0.82s | Fresh fetch |
| Blocklist.de (apache) | 10,342 | OK | 0.72s | Fresh fetch |
| SGB (Turkiye) | 10,000 | OK | 7.44s | Fresh fetch |
| Blocklist.de (ssh) | 5,116 | OK | 0.27s | Fresh fetch |
| Blocklist.de (bots) | 2,566 | OK | 0.27s | Fresh fetch |
| GreenSnow | 2,402 | CACHED | 7.42s | Fetch failed: HttpError: HTTP 503: &lt;!DOCTYPE html&gt; &lt;html style="height:100%"&gt; &lt;head&gt; &lt;meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /&gt; &lt;title&gt; 503 Service Unavailable &lt;/title&gt;&lt;style&gt;@media (prefe |
| Emerging Threats | 1,972 | OK | 0.18s | Fresh fetch |
| Spamhaus DROP | 1,766 | OK | 0.10s | Fresh fetch |
| Tor Exit Nodes | 1,346 | OK | 0.49s | Fresh fetch |
| Blocklist.de (bruteforcelogin) | 854 | OK | 0.25s | Fresh fetch |
| BinaryDefense | 828 | OK | 0.62s | Fresh fetch |
| Blocklist.de (strongips) | 310 | OK | 0.23s | Fresh fetch |
| Spamhaus DROPv6 | 91 | OK | 0.09s | Fresh fetch |
| AbuseIPDB | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
| AlienVault OTX | 0 | SKIPPED | 0.00s | API credentials not configured; fetch skipped |
