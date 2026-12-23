# Postman API testing

## Runnable CI demonstration

The collection uses the public **Postman Echo** service. It includes GET query-parameter checks, a POST JSON payload check and a response-header check. This demonstrates API request/response validation; it does not claim that a real travel booking backend was tested.

### Run locally

```bash
npm install --global newman newman-reporter-htmlextra
newman run 03-postman/booking-api.postman_collection.json --reporters cli,json,htmlextra --reporter-json-export newman-results.json --reporter-htmlextra-export newman-report.html
```

### Automated execution

GitHub Actions runs Newman when this collection or its workflow changes, and can also be started manually from **Actions → Postman API demo tests → Run workflow**.

The workflow uploads `newman-results.json` and `newman-report.html` as the `postman-newman-execution-report` artifact. An execution report should be described as actual only after a workflow run completes; do not commit fabricated sample results.

### Scope and limitations
- Uses `https://postman-echo.com`, a public request-echo service.
- Validates HTTP status, echoed JSON values and response headers.
- Does not validate booking business rules, production authentication, supplier integrations or a live booking database.
- Public service availability and network conditions can affect CI results.
