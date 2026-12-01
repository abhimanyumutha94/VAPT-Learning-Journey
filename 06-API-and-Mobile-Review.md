# API and Mobile Application Review

## Topics
API versioning, hidden endpoints in JavaScript, feature flags, mobile traffic and hardcoded secrets in APKs.

## API review
Map endpoints and versions, authentication methods, object-level authorisation, input validation, rate limiting, error handling and data exposure. Use a test collection and accounts supplied for the assessment; do not publish client collections.

## Mobile review
Inspect only an authorised APK. Review app resources/configuration for embedded credentials, API keys, endpoints and environment settings. Determine whether a discovered value is actually sensitive and usable; public identifiers are not automatically secrets.

## Burp/Postman
If traffic does not appear in Burp, check the client proxy configuration, TLS trust, certificate pinning and whether the app uses a different network stack. Do not bypass controls outside the agreed scope.

## Secure behaviour
Enforce authorisation server-side, retire unsupported API versions, avoid embedding secrets in client applications and apply appropriate mobile transport protections.
