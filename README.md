# R&D Data Capture — QR Tag Generator

Phase 1 prototype for Athena R&D QR code generation and plant tagging.

## Status

**Phase 1: QR Print View** ✅ Complete
- Load cohorts from Airtable
- Select cohort → view plants + metadata
- Filter by Treatment Group and Block
- Generate QR codes (one per plant)
- Print-optimized layout (4 tags per row)

**Next: Phase 2 — Data Entry Form** (scans QR → opens form for weekly measurements)

## How to Use

### Local Development

1. Get your Airtable API token from https://airtable.com/account/tokens
2. Open `index.html` in a text editor
3. Find this line: `const TOKEN = "..."`
4. Replace with your actual token
5. Open `index.html` in your browser

### Deployment (Production)

⚠️ **Do NOT commit the token to GitHub.** 

For production use, we need a server-side proxy:
- Frontend makes requests to your own server
- Server forwards to Airtable API using a secured token
- This keeps the token off the public internet

### Data Model

Uses the **Cohort Data** base (`appcY8Ch8OTthFSPA`):
- **Cohorts** table — one record per cohort
- **Treatments** table — linked to Cohorts
- **Plants** table — linked to Cohorts + Treatments

### QR Code Format

Each QR encodes a URL:
```
https://build.athena.ag/observe?plant=C20-T1-B1-1
```

This will be the entry point for Phase 2 (data entry form).

### Customization

- **QR Base URL** — change the domain/path if needed
- **Tag Layout** — CSS `@media print` controls print layout (4 cols per row)
- **Filter Fields** — edit `filterByFormula` in JS to change what filters show

## Files

- `index.html` — Complete single-page app (no build needed)

## Next Steps

1. **Phase 2 Build** — Data entry form (POST to Airtable Plant Observations)
2. **Server Proxy** — Secure token handling for production
3. **Cohort 20 Setup** — Seed real plant data for your first live trial
