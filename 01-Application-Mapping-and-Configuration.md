# Application Mapping and Configuration Review

## Topics
Registration workflow, application entry points, roles and permissions, server/framework fingerprinting, client-side review, component identification, CMS checks, platform configuration and debug endpoint exposure.

## Method
1. Identify pages, forms, APIs, parameters, cookies and user roles.
2. Register only approved test accounts and note verification/security controls.
3. Review client-side JavaScript for exposed routes, configuration and sensitive data; never publish real secrets.
4. Identify components and compare versions with trusted advisories.
5. Check CMS-specific paths and configuration only when the technology is confirmed.
6. Review platform settings, HTTP methods, headers, TLS and error handling.
7. Check known debug/management paths within scope. A `200` response alone does not prove exposure; inspect the response and access controls.

## Reporting
Document the exact endpoint, role, request/response, security impact and recommended control. Do not report a vulnerability solely because a path exists or returns a generic page.
