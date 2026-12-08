# Islamic Finance Calculator

BETA. Murabaha equal-installment schedules and ijara rent and schedule (annuity model). Arithmetic only. **Not a fatwa and not a Sharia compliance certificate:** have a qualified scholar review real contracts.

## Endpoints
- `GET /health`
- `GET /v1/unsupported`: cases not covered
- `POST /v1/murabaha`
- `POST /v1/ijara`

Hosted version on RapidAPI (free plan): https://rapidapi.com/salatrirtech/api/islamic-finance-calculator . The free host may sleep (about 1 min cold start).

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production. MIT license.
