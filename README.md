# Aravinth Kumar | Angular Portfolio

A static portfolio with project highlights, technical skills, and a bundled Angular dashboard that compares standard rendering with CDK Virtual Scroll on 100,000 synthetic inventory records.

## Run locally

Use Node.js 22 or 24. Open a terminal at the folder containing this README and start the local preview.

```powershell
npm.cmd start
```

On macOS or Linux, use `npm start`. Open `http://localhost:8080`. A dependency install is unnecessary for the portfolio preview. The Angular demo is already built and included.

On the dashboard, compare **Rows in the DOM** between both rendering modes and choose **Jump to end** to verify that SKU `INV-100000` is reachable. The demo starts in Virtual scroll mode; Standard mode mounts every matching row and may make the browser temporarily unresponsive. Search uses RxJS debouncing before filtering.

## Host on any static web server

Publish the contents of `docs/` and preserve the folder structure. GitHub Pages can use `main` and `/docs` as its publishing source. The portfolio and demo have no API, external font, or account requirement.
