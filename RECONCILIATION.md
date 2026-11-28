# Site 3 reconciliation

Evidence collected on 28 November 2026 against baseline `2a6763a`.

| Area | Verified result |
|---|---|
| HTTP roots | Apex, app and dev each returned HTTP 200 on port 80 with no redirect. |
| HTTPS roots | All three returned HTTP 200 with successful certificate verification. Main and dev included Permissions-Policy. App omitted it. |
| Nginx | All three HTTP-only site configs and all three corresponding site configs were enabled. On EC2, nginx -t passed with six port-80 server-name conflict warnings across IPv4 and IPv6. |
| Dev service | The dev root displayed the SignalDesk development marker and advertised Express/4.17.1. The active service used /var/www/dev with NODE_ENV=development. Express 4.17.1 was installed there. Deployed server.js and package-lock.json matched the repository hashes. |
| Environment fixture | Both .env and .env.example-exposed were present in the app web root. Both matched the repository template by SHA-256. |
| Git fixture | The deployed app .git directory contained exactly two regular files, HEAD and config. The inventory contained no Git objects or repository history. |
| OpenAPI fixture | Deployed openapi.json matched the repository hash. The specification lists GET /health, GET /api/status and GET /tasks. |
| DNS | Apex, app and dev had the expected A records. The legacy CNAME targeted legacy-placeholder.example.invalid. SPF was v=spf1 -all and DMARC was v=DMARC1; p=reject;. CAA authorized Let's Encrypt for ordinary and wildcard issuance. |
| DNSSEC | The public DS matched the active Route 53 key. A validating resolver authenticated both the DS and the expected apex A answer. |
| Network | Port 3000 listened on the instance. The attached security group allowed public IPv4 ingress on 80 and 443, restricted SSH to an admin /32, and had no inbound rule for port 3000. AWS confirmed removal of the temporary desktop SSH rule. |

## Validation scope

The baseline CloudShell validator reported 46 passed, 2 warnings and 0 failed
with exit code 0. Nginx and Terraform were unavailable in CloudShell. The
separate EC2 Nginx test is recorded above. Terraform validation remains open.

Host-side fixture presence and hashes were verified. External response status,
content type and content identity for the individual app fixture URLs remain
unverified in this reconciliation. The root checks cover only `/`.
