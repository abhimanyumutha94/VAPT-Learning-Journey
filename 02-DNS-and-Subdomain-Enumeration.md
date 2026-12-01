# DNS and Subdomain Enumeration

## Topics
WHOIS, A/AAAA, CNAME, MX, NS, TXT, SOA records; subdomain discovery; DNS resolution; CNAME review; deduplication.

## Example Windows commands
```powershell
Resolve-DnsName example.com
Resolve-DnsName example.com -Type MX
Resolve-DnsName example.com -Type NS
Resolve-DnsName example.com -Type TXT
Resolve-DnsName app.example.com -Type CNAME
```

Replace `example.com` only with a domain that is in your authorised scope.

## Review points
- Check whether discovered names resolve and record the record type and answer.
- A CNAME may point to a third-party service; do not claim takeover without careful validation and authorisation.
- A failed DNS response can be transient or resolver-specific; verify before classifying.
- Deduplicate case-insensitively and preserve the original source.

## Evidence
Keep the raw output, a cleaned inventory, timestamp, resolver used and any manual-review notes.
