# Release v3.0.10020 (2026-11-27)

## Overview

Major refactor and expansion release with 20 new security modules, modular architecture improvements, and 275 unit tests.

## What's New

### Architecture Improvements
- **SecurityAnalysisHandler refactored** from 1482 LOC God-class into modular architecture
  - Facade pattern: `SecurityAnalysisHandler` (~250 LOC)
  - 4 specialized handlers: `InjectionScanHandler`, `ReconScanHandler`, `NetworkAuditHandler`, `AppSecScanHandler`
  - Shared dependencies: `ScanHandlerDeps`
- **ScanContext → ScanConfig** unification eliminates v2→v3 duplication
- **GeoUtils extraction** consolidates geolocation logic (removes 50+ LOC duplication)
- **Jackson integration** for robust JSON endpoint extraction (fallback to regex)

### 20 New Security Modules

| Module | Description |
|--------|-------------|
| **BusinessLogicAuditor** | State-transition flaws, horizontal escalation, business rule bypass |
| **CachePoisoningChecker** | Cache-key conflicts, age header injection, shared cache poisoning |
| **ClickjackingDetector** | X-Frame-Options bypass, Drag-to-Reload, CSP frame-ancestor weaknesses |
| **CommandInjectionDetector** | Shell metacharacter payloads, blind OOB detection |
| **CrlfInjectionDetector** | HTTP response splitting, log injection, header smuggling |
| **HostHeaderInjectionChecker** | Host header override, internal routing abuse, password reset poisoning |
| **HttpMethodsEnumerator** | OPTIONS sweep, uncommon verbs (TRACE/DEBUG/PATCH) |
| **HttpRequestSmugglingDetector** | CL.TE / TE.CL / TE.TE desync, response queue poisoning |
| **IdorFuzzer** | Horizontal escalation via ID manipulation (numeric/UUID/JWT claim patterns) |
| **LfiRfiDetector** | Local/remote file inclusion, PHP wrappers, zip:// and phar:// protocol abuse |
| **MassAssignmentChecker** | Over-posting detection, hidden field enumeration (JSON/form/query) |
| **NoSqlInjectionDetector** | MongoDB operator injection, NoSQL-specific blind techniques |
| **OAuthOidcChecker** | Open redirect in redirect_uri, state/nonce reuse, issuer confusion |
| **OpenRedirectChecker** | Whitelist bypass (trailing slash, subdomain prefix), Referer/X-Original-URL tricks |
| **PathTraversalDetector** | Encoding bypass (double-encode, unicode, case variation), symlink resolution |
| **PrototypePollutionDetector** | JavaScript constructor pollution, nested property gadgets |
| **RaceConditionTester** | Time-window probe, concurrent request batching, condition monitoring |
| **RateLimitAuditor** | Header-based limit bypass, IP/user-agent/token rotation |
| **SecurityHeadersAuditor** | CSP/X-Content-Type/X-XSS-Protection/Referrer-Policy/Permissions-Policy audit |
| **SensitiveDataExposureScanner** | PII detection, error message enumeration, debug info leak |

### New Features
- **Scan Profiles** — 5 ready-made templates
  - Passive (minimal footprint)
  - Quick (fast scan)
  - OWASP Top 10 (compliance-focused)
  - API Security (API-specific checks)
  - Full (all checks enabled)

- **Unified Findings Export** — CSV/XML/HTML now includes all discovery types
  - Previously: port scan results only
  - Now: vulnerabilities, metadata, infrastructure, services

- **Quality Metrics**
  - 275 unit tests (up from 180)
  - V3ModulesTest: 80 tests covering all 20 new modules
  - SsrfDetectorTest: 14 tests for SSRF edge cases
  - 100% pass rate on all tests

## Security Fixes Applied in v3

- **ProxyRoutingService** — fixed race condition with volatile callbacks
- **AuthCrawler** — thread-safe session handling with synchronizedList
- **SslTlsAuditor** — eliminated duplicate buildTrustAllContext()
- **GeolocationService** — HTTP→HTTPS enforcement
- **HeartbleedChecker** — secure random client_random generation
- **ApiSecurityModeService** — added 50ms rate-limit probe delay (DoS prevention)
- **VulnerabilityScanner** — corrected PHP EOL logic (< 8.1)

## Technical Details

**Build & Deployment**
- Java 21 with JPMS (Java Platform Module System)
- JavaFX 21.0.5 for desktop UI
- Maven fat-jar with all dependencies (1.7 MB)
- Jackson 2.17.2 for JSON parsing

**Code Quality**
- ArchUnit module boundary tests
- FXML resource validation
- Resource bundle parity (EN/IT/RU)
- No breaking changes from v3.0.10000

## Download

https://github.com/episkob/anibus-releases/releases/tag/v3.0.10020

## Breaking Changes

None — fully backward compatible with v3.0.10000 scans.

## Known Issues

None reported.

## Next Steps

See [roadmap](https://github.com/episkob/anibus/tree/main/technical-debt/ROADMAP_V4.html) for v3.0.11000 and v4.0 plans.
