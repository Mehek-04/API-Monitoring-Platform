# PulseWatch — API Monitoring Dashboard

A browser-based API monitoring prototype built with **HTML, CSS and JavaScript**. It lets a user register HTTP endpoints, trigger manual checks and inspect response latency and recent check events.

**Live demo:** https://api-monitoring-platform-five.vercel.app  
**Source:** https://github.com/Mehek-04/API-Monitoring-Platform

## Product capabilities
- Add and remove HTTP/HTTPS endpoint monitors.
- Run manual GET and HEAD checks.
- Configure an expected HTTP status.
- Bound requests with an eight-second timeout.
- Display operational, issue and unchecked states.
- Review response latency and recent check events.
- Persist monitor configuration in browser localStorage.

## Engineering highlights
- Fetch API requests with AbortController timeout handling.
- Response status and latency measurement.
- Explicit monitor state and event rendering.
- Browser persistence and Node.js automated smoke checks.
- Responsive dashboard layout.

## Run locally
Open `index.html` in a modern browser.

Run checks with Node.js 20 or newer:
```bash
npm test
npm run check
```

## Important limitations
Checks are manual and run from the visitor's browser, not from a continuously running server. CORS can block browser requests even when an API is healthy. The event log is session-only. There are no scheduled checks, server-side probes, alert notifications, authentication, shared team data or SLA guarantees. Only monitor endpoints you own or are authorized to check.

## Production engineering roadmap
A production monitor would need server-side probe workers, scheduled execution, durable time-series storage, alert deduplication, notification channels, access control and clear uptime/latency calculation rules.

## Interview discussion
Explain why browser CORS behavior is not a reliable server-health signal, and how a backend probe worker and time-series data model would improve the design.
