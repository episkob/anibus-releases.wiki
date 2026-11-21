# Proxy & Anonymity

Anibus includes a built-in proxy management system for traffic anonymization and bypass.

## Automatic Proxy Harvesting

**ProxyHarvester** collects proxies from public sources without API keys:
- ProxyScrape v2 (HTTP and SOCKS5)
- GitHub TheSpeedX/PROXY-List
- GitHub hookzof/socks5_list

## Validation

Collected proxies are automatically tested for availability with geolocation via ip-api.com. Only live proxies remain in the pool.

## Proxy Chains

Proxy chains of arbitrary depth are supported via HTTP CONNECT tunneling — for multi-layer anonymization.

## Tor

Enable the **Tor** transport in the Proxy panel. Traffic will be routed through the Tor network (requires a running Tor instance on the local machine).

## Rotation Modes

Proxies can be configured to rotate automatically on each request or when a block is detected.

## Geo-Routing

**GeoRoutingStrategy** automatically selects proxies based on the target's geography to reduce latency and improve relevance.

## Proxy Panel UI

The **Network → Proxy** tab shows:
- Active proxy status
- Available proxies list
- Chain order
- Statistics: candidates / live / countries / phase
- Proxy activity log
