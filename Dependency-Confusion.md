# Dependency Confusion

Dependency confusion is a software supply-chain risk that can occur when package managers resolve internal package names from an untrusted public registry.

Review dependency manifests and lockfiles, private package names/scopes, registry configuration, package source, version pinning, and integrity checks.

Use an approved test repository or controlled lab to validate resolution behaviour. Do not publish malicious packages or execute untrusted installation scripts in production. A similarly named public package is not, by itself, proof of exploitability.
