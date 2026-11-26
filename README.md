# Aravinth Kumar | Angular Portfolio

A static portfolio with project highlights, technical skills, and a bundled Angular dashboard that compares standard rendering with CDK Virtual Scroll on 1,000 synthetic inventory records.

## Run locally

Use Node.js 22 or 24. Open a terminal at the folder containing this README and start the local preview.

```powershell
npm.cmd start
```

On macOS or Linux, use `npm start`. Open `http://localhost:8080`. A dependency install is unnecessary for the portfolio preview. The Angular demo is already built and included.

On the dashboard, compare **Rows in the DOM** between both rendering modes and choose **Jump to end** to verify that SKU `INV-1000` is reachable. The portfolio displays results from a Chromium test. Live counts can vary with viewport and scroll position.

## Host on any static web server

Publish the contents of `docs/` and preserve the folder structure. GitHub Pages can use `main` and `/docs` as its publishing source. The portfolio and demo have no API, external font, or account requirement.
