# Module 3 – Web Application VAPT

## Objective
Assess application behaviour, trust boundaries, authentication, session management, client-side exposure, APIs and configuration in an authorised test environment.

## Topic checklist

### Application mapping and configuration
- [ ] Test user registration process
- [ ] Identify application entry points
- [ ] Review client-side code for security issues
- [ ] Detect use of vulnerable components
- [ ] Test for CMS vulnerabilities
- [ ] Verify application platform configuration security
- [ ] Check debug endpoints such as `/debug`, `/actuator` and `/console`
- [ ] Review web server/version, framework and application technology
- [ ] Review roles and permissions
- [ ] Identify API versions and hidden JavaScript endpoints/logic
- [ ] Review feature flags and mobile traffic where relevant

### Authentication and session security
- [ ] OTP reuse and predictability
- [ ] OTP brute force and rate-limit bypass
- [ ] Session token exposure in URLs
- [ ] Session replay
- [ ] Account lockout bypass
- [ ] Password spraying (controlled, explicitly authorised testing only)
- [ ] Verify old password invalidation after password reset
- [ ] Broken authentication and session management

### Advanced web/API topics
- [ ] Dependency confusion
- [ ] HTTP request smuggling
- [ ] Host header injection
- [ ] Password reset poisoning
- [ ] Web caching and web cache poisoning
- [ ] Sensitive data in client-side code

## Core tools
Burp Suite Professional, Postman, browser developer tools, Nmap, WhatWeb, Nikto and SQLMap. Use only where appropriate and permitted.

## Testing approach
Map the application → understand roles and trust boundaries → form a test hypothesis → make a controlled request → compare expected and actual behaviour → validate impact → document evidence and remediation.

## Lab
The user's local OWASP Juice Shop lab has been used at `http://127.0.0.1:3000`. Keep all lab evidence local and sanitise it before publishing.
