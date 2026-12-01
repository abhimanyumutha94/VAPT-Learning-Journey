# HTTP Request Smuggling

Request smuggling can occur when a front-end proxy and back-end server disagree about HTTP request boundaries.

Key concepts include Content-Length, Transfer-Encoding, CL.TE, TE.CL, TE.TE, connection reuse, and request desynchronisation.

Use a dedicated lab with a known proxy/backend arrangement and explicit approval. A timeout alone is not proof. Document reproducible request/response evidence and demonstrated impact.
