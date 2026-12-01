# Session Management Testing

## Topics
Session token in URL, session replay, session lifecycle and invalidation.

## Test principles
- Check whether session identifiers appear in URLs, browser history, referrer headers, logs or screenshots.
- Check cookie flags and token rotation after login, privilege changes and password reset.
- In a controlled test account, determine whether a previously issued session remains usable after logout, reset or other invalidation events.
- Do not copy or publish real session tokens.

## Secure behaviour
Session identifiers should be unpredictable, protected in appropriately configured cookies, rotated at security-sensitive transitions and invalidated server-side when required.

## Evidence
Use redacted requests/responses. Replace token values with `[REDACTED]` while preserving the relevant parameter or cookie name.
