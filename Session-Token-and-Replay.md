# Session Tokens in URLs and Session Replay

Session identifiers in URLs can leak through browser history, logs, copied links, and referrer information. Confirm that a parameter is an actual authentication credential rather than assuming every parameter named `token` is a session token.

For replay testing, use a designated account, capture a harmless authenticated request, log out or allow the session to expire, and verify whether the old session is rejected.

Sanitise cookies and tokens in all evidence. A replayed request during an active session is not automatically a vulnerability.
