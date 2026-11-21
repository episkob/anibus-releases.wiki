# Features

## Network Scanning

### TCP Port Scanner
- Multi-threaded scanning (10–500 threads)
- Banner grabbing and service version detection
- Stealth mode: source port spoofing (53, 80, 443), firewall bypass
- Routing through proxy

### UDP Scanning
Covers key UDP services: DNS (53), NTP (123), SNMP (161/162), mDNS (5353), TFTP (69), DHCP (67/68), NetBIOS (137), SSDP/UPnP (1900).

### Service Detection & Fingerprinting
- OS detection via TTL analysis and banners
- Passive fingerprinting (Nmap-style)
- CDN, WAF and Cloudflare detection
- IoT device and IP camera detection (RTSP, ONVIF) *(work in progress)*
- Container detection (Docker, Kubernetes)
- Identity Provider detection (Keycloak, etc.)

## Reconnaissance

### Passive Recon
- HTTP response headers, status, final URL
- Meta tags, email addresses on page
- `robots.txt`, `sitemap.xml`
- Favicon fingerprint (SHA-256)
- Cookie flags audit
- CSP header parsing
- CSRF token extraction

### Subdomain Enumeration
- **Passive**: Certificate Transparency logs (crt.sh, up to 500 records)
- **Active**: DNS brute-force with a built-in wordlist (~80 keywords: www, api, admin, vpn, k8s, redis, grafana…)
- Custom wordlist support
- DNS verification of all discovered subdomains

### DNS & Network
- DNS Zone Transfer (AXFR)
- WHOIS Lookup
- ASN Lookup
- Traceroute with topology visualization (hop→hop graph)
- HTTP/2 and HTTP/3 Detection

### SSL/TLS Audit
- Outdated protocol detection (SSLv2, SSLv3, TLS 1.0/1.1)
- Weak cipher detection (NULL, EXPORT, RC4, DES, 3DES, MD5)
- Full certificate chain analysis: expired, self-signed, expiring within 30 days
- Heartbleed checker

## Web Vulnerabilities

| Module | Description |
|--------|-------------|
| SQL Injection | Full scan with custom payload lists, DB metadata extraction |
| XSS (Reflected) | Scan on target and on endpoints from JS analysis |
| CORS Misconfiguration | CORS policy checks |
| SSRF | Out-of-band detector with local callback server |
| XXE | XML External Entity |
| SSTI | Server-Side Template Injection |
| Path Traversal / LFI | Directory traversal |
| Command Injection | OS command injection |
| HTTP Request Smuggling | Request smuggling detection |
| Host Header Injection | Host header manipulation |
| IDOR Fuzzer | Object reference enumeration |
| NoSQL Injection | MongoDB and others |
| Cache Poisoning | Web cache poisoning |
| Race Condition | Race condition testing |
| Mass Assignment | Parameter binding vulnerabilities |
| CRLF Injection | CRLF injection |
| OAuth/OIDC Misconfiguration | OAuth flow misconfigurations |
| Prototype Pollution | JavaScript prototype pollution |
| Business Logic Audit | Business logic vulnerabilities |
| Rate Limit Audit | Rate limiting checks |
| Sensitive Data Exposure | Sensitive data leakage |
| Clickjacking | X-Frame-Options checks |
| Security Headers Audit | HTTP security headers audit |
| HTTP Methods Enumeration | Allowed HTTP methods |
| WAF Bypass Test | WAF evasion attempts |
| Subdomain Takeover | Dangling DNS checks |

## API & Specialized Scans

- **GraphQL** — introspection and schema analysis
- **OpenAPI/Swagger** — API security mode against spec
- **WebSocket** — detection and security audit
- **Directory Bruteforcer** — path brute-forcing
- **Param Miner** — hidden HTTP parameter discovery
- **Authenticated Crawl** — crawling with auth (Basic, Bearer, Digest, Form, OAuth2, NTLM)
- **HAR/Postman Parser** — import traffic from HAR files and Postman collections
- **Cloud Metadata Probe** — cloud instance metadata checks (AWS, GCP, Azure)

## CVE & Vulnerability Intelligence

- **CVE Lookup** — local cache with NVD 2.0 API, CVSS v3 scoring
- **EPSS Scoring** — probability of CVE exploitation within 30 days
- **CISA KEV** — known exploited vulnerabilities list
- **Service Misconfiguration** — Redis, MongoDB, Elasticsearch, Docker
- **Container Exposure** — Docker API, Kubernetes API, Kubelet, etcd

## Scheduler & History

- **Scan Scheduler** — recurring scans on a defined interval
- **Scan History** — persistent scan history
- **Scan Diff** — compare current results against a previously saved XML scan
