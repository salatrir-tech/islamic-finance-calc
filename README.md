# Islamic Finance Calculator

BETA. Free host may sleep (about 1 min cold start). Murabaha and ijara payment schedules. Arithmetic only. Not a fatwa and not a Sharia compliance certificate: have a qualified scholar review real contracts.

## Endpoints
- GET /health: Health check
- GET /v1/unsupported: List unsupported cases
- POST /v1/murabaha: Murabaha equal-installment schedule
- POST /v1/ijara: Ijara rent and schedule (annuity model)

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production.

MIT license.
