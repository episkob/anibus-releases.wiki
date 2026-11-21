# JavaScript Analysis (JS Leaks)

This module analyzes JavaScript files on the target to discover data leaks and hidden infrastructure.

## Analysis Depth

| Mode | Description |
|------|-------------|
| **Basic** | Fast scan — endpoints and obvious secrets |
| **Deep** | Data structures, DB schemas, architectural patterns |
| **Comprehensive** | Full analysis including Source Maps |

## What It Finds

### Endpoints
API endpoints with HTTP methods and request parameters.

### Sensitive Info
Hardcoded secrets:
- API keys and tokens
- Passwords and secrets
- Private keys
- Credentials

### Data Structures
JavaScript data structures — helps understand the application's data model.

### DB Schemas
Inferred database schemas from JS code (table names, field names, types).

### Architecture
Architectural patterns: frameworks, libraries, external services.

## Source Map Analyzer
If the target exposes `.map` files, Anibus recovers the original source code and analyzes sensitive context.

## Authenticated Crawling
For analyzing protected applications, the following auth methods are supported:
- Basic Auth
- Bearer Token
- Digest Auth
- Form-based (login/password via form)
- OAuth2
- NTLM

## JWT Analyzer
Extracts and analyzes JWT tokens found in JavaScript files.

## AI Summary
An executive summary of findings is generated in English and Russian.

## Results in the UI
- **Tree view** — hierarchical display of discovered data
- **Statistics** — counters per category
- **Detail output** — full text of findings
