# OTP and Authentication Testing

## Topics
OTP reuse/predictability, brute-force resistance, rate limits, account lockout and password spraying.

## Test principles
- Use designated test accounts and a low-volume test plan agreed in writing.
- Check OTP expiry, one-time use, binding to the correct account and transaction, and invalidation after success.
- Review attempt limits, progressive delays, lockout behaviour and monitoring.
- Verify whether lockout controls can be bypassed across endpoints or workflows without generating excessive requests.
- Password spraying is high risk; perform only with explicit authorisation, test accounts and agreed limits.

## Secure behaviour
OTP values should be unpredictable, short-lived, single-use and bound to the intended user/action. Authentication controls should apply consistently across relevant endpoints and generate appropriate monitoring signals.

## Evidence
Record test account (use a dummy identifier), time, attempt count, response behaviour and server-side controls. Never include real OTPs or passwords in a public repository.
