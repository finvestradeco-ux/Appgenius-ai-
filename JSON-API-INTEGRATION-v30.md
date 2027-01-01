# JSON API integration — v30

The main AppGenius AI Express API now uses a dedicated JSON error middleware after its routes and static handler. This complements the existing `express.json()` request parser and the existing JSON request/response contracts in the web API and Genius API Gateway.

## Behaviour

- Malformed JSON request bodies return HTTP 400 with `code: INVALID_JSON`.
- JSON bodies over the configured 1 MB parser limit return HTTP 413 with `code: JSON_BODY_TOO_LARGE`.
- Unsupported request encodings return HTTP 415 with `code: UNSUPPORTED_JSON_ENCODING`.
- Unexpected server errors return a generic HTTP 500 JSON response; internal exception details are not exposed.
- If response headers have already been sent, the middleware delegates to Express's next error handler.
- The Razorpay webhook raw-body parser remains registered before the JSON parser so signature verification continues to use the exact raw request bytes.

## Validation

Run `node tests/json-api.mjs` for the focused middleware checks, or `node scripts/verify-all.mjs` for the full project verification suite.

This is an API-layer integration improvement, not a database migration. PostgreSQL runtime cutover and live provider verification remain separate outstanding tasks.
