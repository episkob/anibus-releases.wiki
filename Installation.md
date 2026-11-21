# Installation & Usage

## Requirements

- **Java 21** or later ([download](https://adoptium.net/))
- 512 MB RAM minimum
- Network access (for active scans)

## Download

Grab the latest `anibus-X.X.X.jar` from the [Releases](https://github.com/episkob/anibus-releases/releases) page.

## Run

```bash
java -jar anibus-3.0.10000.jar
```

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `F5` | Start scan |
| `Escape` | Stop scan |
| `Ctrl+S` | Export results |
| `Ctrl+L` | Clear console |
| `Ctrl+F` | Search in console |

## Wordlists (optional)

Load custom wordlists via **Actions → Wordlists**:

- **Subdomain wordlist** — for subdomain brute-force (`.txt`, `.lst`)
- **SQLi payloads** — for the SQL Injection scanner
- **Endpoints** — for directory brute-forcing

## First Scan

1. Enter a target in the host field (IP, domain, or URL)
2. Set the port range (e.g. `1-10000`)
3. Set thread count (default: 100)
4. Click **Start Scan** or press `F5`
