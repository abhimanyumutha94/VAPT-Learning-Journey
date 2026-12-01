# Scope and Reconnaissance Fundamentals

## Purpose
Reconnaissance gathers information about an authorised target to understand its attack surface and plan later assessment activities.

## Passive vs active
- **Passive:** uses publicly available information without directly probing target infrastructure.
- **Active:** sends traffic or queries to target-controlled systems and may be logged or rate-limited.

## Scope controls
Record approved domains, IP ranges, applications, test accounts, excluded systems, testing windows, permitted techniques, rate limits and emergency contacts before testing.

## Deliverable
An asset inventory with asset, type, source, observation time, resolution/status, technology (if known), scope status and notes.

## Common mistakes
- Treating every discovered subdomain as in scope.
- Assuming a DNS record proves a service is live.
- Publishing internal asset data or credentials.
- Failing to record where an observation came from.
