# Password Reset and Client-Side Exposure

## Topics
Old-password validation after reset, password reset poisoning, host-header handling, sensitive data in client-side code, web caching and cache poisoning.

## Test principles
- After a test-account password reset, verify that the old password no longer authenticates and that existing sessions/tokens follow the documented invalidation policy.
- Review reset links for expiry, single use, account binding and trusted host construction.
- Assess whether untrusted host headers influence absolute reset URLs; use only approved test accounts and domains.
- Review JavaScript bundles and source maps for accidental exposure. Never copy secrets into public notes.
- Check caching of authenticated or sensitive responses and whether untrusted headers can influence cache keys or content.

## Secure behaviour
Reset tokens should be short-lived, single-use and securely generated. Sensitive responses should have suitable cache controls. Host-derived links should use trusted canonical configuration.
