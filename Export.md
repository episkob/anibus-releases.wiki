# Exporting Results

## Formats

| Format | Description |
|--------|-------------|
| **CSV** | Spreadsheet — easy to process in Excel or Python |
| **XML** | Structured format, used for Scan Diff |
| **HTML** | Readable report for sharing with clients |
| **PDF** | Final report for documentation |

## How to Export

Click **Export** on the Overview tab or press `Ctrl+S`.

## Scan Diff

To compare two scans of the same target over time:
1. Save the first scan as XML
2. Run a new scan
3. Actions → Scan Diff → select the saved XML

Anibus will show what changed: new open ports, closed services, new vulnerabilities.
