# Debug and Diagnostic Endpoint Testing

Check whether development, diagnostic, monitoring, metrics, framework-console, or server-status endpoints are unintentionally exposed.

Compare status code, response body, content type, headers, and redirects. Determine whether the response is a real diagnostic resource or simply the application's default page.

An HTTP 200 response alone does not establish that a debug endpoint is present. Record exact sanitised evidence and confirmed impact.
