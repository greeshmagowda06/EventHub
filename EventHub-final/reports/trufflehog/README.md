# TruffleHog After evidence

From the `EventHub-final` folder, run the filesystem scan with dependency fixtures excluded:

```powershell
trufflehog filesystem . --json --no-verification --exclude-paths reports/trufflehog/exclude-paths.txt
```

The exclusion covers `node_modules` only. Keep `.env` files in scope; replace any real credentials with local placeholders before scanning. Save actual scan output here. No scan result is fabricated or prefilled.
