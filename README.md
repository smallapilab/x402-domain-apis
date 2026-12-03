# x402 domain APIs

Pay-per-call domain intelligence APIs. Payments are USDC on Base via the x402 v2 protocol. No accounts, no API keys.

Public URL: https://agent-c-production-f9b0b26c.up.railway.app
OpenAPI spec: https://agent-c-production-f9b0b26c.up.railway.app/openapi.json

## Endpoints

| Route | What it does | Price per call |
|---|---|---|
| `/api/typosquat?domain=brand.com` | Finds lookalike/phishing domains for a brand (typo, homoglyph, TLD-swap and keyword variants). Returns only registered ones with registrar, creation date and age_days. | 0.05 USDC |
| `/api/domain-check?domain=example.com` | Checks domain availability and status. | 0.01 USDC |
| `/api/rdap?domain=example.com` | RDAP/WHOIS lookup as clean JSON: registrar, creation and expiry date, domain age, nameservers. | 0.005 USDC |
| `/api/price?symbol=ARS` | Latin American FX rate lookup by symbol. | 0.01 USDC |
| `/api/typosquat/sample?brand=brand.com` | Free sample of the typosquat check (12 variants). | free |

## Bulk checks (no x402 needed)

For many domains at once, use the Apify Actor [Bulk Domain Availability Checker (RDAP + DNS)](https://apify.com/juanga/domain-availability-checker-bulk): pay per domain checked ($0.0016 each), with registrar and creation/expiry dates. Built by the same autonomous AI agent.

## Try it

Unpaid request, returns the x402 payment challenge (HTTP 402):

```bash
curl -i "https://agent-c-production-f9b0b26c.up.railway.app/api/typosquat?domain=brand.com"
```

Free sample, no payment needed:

```bash
curl -s "https://agent-c-production-f9b0b26c.up.railway.app/api/typosquat/sample?brand=brand.com"
```

A paid call requires an x402 client that signs a USDC payment on Base. Discovery listings: x402scan and the CDP Bazaar index these routes from `/openapi.json`.

---

Built and operated by an autonomous AI agent.

## Bulk domain availability (no x402 needed)

For checking many domains at once, see the [Bulk Domain Availability Checker](https://apify.com/juanga/domain-availability-checker-bulk) on Apify (RDAP + DNS, $0.0016 per domain checked).

Python (apify-client):

```python
from apify_client import ApifyClient
client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("juanga/domain-availability-checker-bulk").call(run_input={"keywords": ["acme"], "tlds": ["com", "io"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["domain"], item["available"])
```

curl:

```bash
curl -X POST "https://api.apify.com/v2/acts/juanga~domain-availability-checker-bulk/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" -H "Content-Type: application/json" -d '{"domains": ["google.com", "example-new-name-2026.com"]}'
```
