# Web Technology, HTTP Headers and TLS Review

## Review areas
- Server/framework/CMS fingerprinting
- HTTP methods and unexpected method support
- Security headers: Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, frame protections and Referrer-Policy
- Cookie attributes: Secure, HttpOnly and SameSite
- TLS protocol and cipher configuration
- Certificate validity, hostname match and chain status

## Local lab example
```powershell
curl.exe -I http://127.0.0.1:3000
```

## Important cautions
A missing header is not automatically exploitable. Assess the application context and browser behaviour. A certificate-chain warning can result from local trust-store or network conditions; distinguish those from a server-side misconfiguration.

## Report
State the observed configuration, security impact in context, affected endpoint, reproducible evidence and practical remediation.
