
# Threat Intelligence Enrichment Methods

In this project, domain enrichment was achieved via:
1. **CSV Lookups:** Local lists of known bad domains (from abuse.ch / AlienVault OTX).
2. **REST API:** On-demand lookups via curl to VirusTotal API.
3. **Correlation Searches:** Automated enrichment triggered by search matches.

Example CSV structure:
```csv
domain,severity,threat_type
bad-domain.com,high,malware
suspicious.net,medium,c2
```
