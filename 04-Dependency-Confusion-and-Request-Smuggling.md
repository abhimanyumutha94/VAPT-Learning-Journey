# Dependency Confusion and HTTP Request Smuggling

## Dependency confusion
Review package naming, dependency sources, lockfiles, private registry configuration and namespace controls. Do not attempt to publish a package or trigger installation in a real environment without explicit approval.

## HTTP request smuggling
Understand front-end/back-end parsing differences, especially inconsistent message framing. Testing can disrupt shared services; use a purpose-built lab or a specifically approved test window and methodology.

## Secure controls
Use trusted registries, namespace protections, dependency pinning and integrity verification. Ensure proxy and origin servers parse request boundaries consistently and reject ambiguous framing.

## Reporting
Describe the affected architecture, evidence, prerequisites and impact. Avoid disruptive payloads against production systems.
