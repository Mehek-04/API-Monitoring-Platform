# PulseWatch — API Monitoring Dashboard

A browser-based API monitoring dashboard prototype. Users can register HTTP endpoints, run manual checks, view response times and inspect a session event log.

## Features
- Add and remove HTTP/HTTPS endpoint monitors
- GET and HEAD requests with configurable expected status
- Eight-second request timeout
- Operational / issue / unchecked status
- Response latency and average latency summary
- Recent check event log
- Browser localStorage persistence for monitor configuration
- Responsive dashboard and automated smoke tests

## Run locally
Open `index.html` in a modern browser. No build step is required. Run checks with Node.js 20 or newer:

```bash
npm test
npm run check
```

## Important limitations
Checks run manually from the visitor's browser, not from a continuously running server. Browser CORS policies can block requests even when a service is healthy. The event log is session-only. There are no scheduled checks, server-side probes, alert notifications, authentication, shared team data or SLA guarantees. Only monitor endpoints you own or are authorized to check.

## Deploy
Import this repository into Vercel. The included `vercel.json` serves the static dashboard.

## Stack
HTML · CSS · JavaScript · Fetch API · AbortController · Web Storage API · Node.js test runner
