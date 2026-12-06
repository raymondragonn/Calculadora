# Calculadora

A basic calculator built with plain HTML, CSS and JavaScript, installable as a Progressive Web App.

**Category:** Personal · Learning project
**Status:** Completed
**Stack:** HTML · CSS · JavaScript · PWA (Web App Manifest + Service Worker)

## Features

- Basic arithmetic: addition, subtraction, multiplication and division.
- Single-number operations: reciprocal (1/x), square (x²), square root (√) and sign change (±).
- Controls: percent, clear entry (CE), clear (C), backspace and decimal point.
- Installable PWA with a manifest and icons; a service worker caches the app for offline use.

## Getting started

No build step. Serve the folder with any static server (the service worker needs `http://localhost` or HTTPS):

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open the URL shown in the terminal.
