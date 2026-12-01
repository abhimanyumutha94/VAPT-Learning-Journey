# Module 1 – Reconnaissance

## Objective
Build an authorised picture of the target's externally visible attack surface before active testing. Record scope, sources, observations and confidence.

## Topic checklist

1. [ ] Scope definition, rules of engagement and target inventory
2. [ ] Passive vs active reconnaissance
3. [ ] WHOIS and domain-registration information
4. [ ] DNS records: A, AAAA, CNAME, MX, NS, TXT and SOA
5. [ ] Subdomain enumeration with Amass and Subfinder
6. [ ] DNS resolution and live-host validation
7. [ ] Subdomain deduplication and asset inventory
8. [ ] Technology, web-server and WAF fingerprinting
9. [ ] Staging, development, test and UAT environment discovery
10. [ ] Historical URL and endpoint discovery (e.g. Wayback Machine)
11. [ ] ASN, IP range and hosting-provider mapping
12. [ ] Port/service discovery as permitted by scope
13. [ ] API, cloud and exposed-service discovery
14. [ ] Reconnaissance summary and handover to scanning

## Workflow
1. Confirm written authorisation and exact in-scope domains/IP ranges.
2. Collect passive information first.
3. Enumerate subdomains and resolve DNS records.
4. Deduplicate results and classify assets.
5. Identify live hosts and technologies.
6. Review historical endpoints and likely non-production assets.
7. Perform active checks only when explicitly permitted.
8. Record sources, timestamps, commands, exclusions and unresolved items.

## Tools
- Amass – subdomain/asset enumeration
- Subfinder – passive subdomain discovery
- `Resolve-DnsName` – DNS record checks on Windows
- Nmap – only for authorised host/port discovery
- WhatWeb – technology fingerprinting on approved targets

## Evidence to retain
Sanitised command output, timestamp, scope reference, resolved asset list, methodology and review notes. Do not publish client-sensitive asset data.

## Learning record
Update each checklist item with Studied / Practiced / Validated / Reported in your own progress log. Do not infer completion from the checklist.
