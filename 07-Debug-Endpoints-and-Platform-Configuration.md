# Debug Endpoints and Platform Configuration

## Example paths to review
`/debug`, `/actuator`, `/console` and other framework-specific management paths.

## Validation
A path returning `200` may serve the normal application shell or a generic fallback. Inspect response body, content type, authentication requirements and whether sensitive operational data is actually exposed.

## Secure behaviour
Disable unnecessary debug/management interfaces in production, restrict operational endpoints to trusted networks and strong authentication, minimise verbose errors and protect configuration/secrets.

## Evidence
Capture the request and relevant redacted response. Record whether the result was a confirmed exposure, a generic response or an item requiring manual review.
