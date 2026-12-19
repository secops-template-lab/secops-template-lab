# Security policy

## Reporting

If you find a security issue in the offline inspector or in any file of this kit, report it with the file name, the version (1.0) and a description of the issue. Do not include production data in the report.

## Design rules followed by the offline inspector

- No network requests, no CDN, no analytics, no telemetry.
- No credentials, tokens or API keys in the file.
- Files are read in the browser with the File API and never uploaded or stored.
- Cell content is rendered as text, never as HTML.
- CSV export prefixes formula-leading characters to prevent spreadsheet formula injection.
- Size and row limits: 25 MB and 200,000 rows per file.

## What the kit never asks for

The kit never needs your Manager credentials, your Sensor shared secret, your licence grant number or any customer data. If a copy of this kit asks for any of those, it is not from us.
