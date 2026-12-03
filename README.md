# RAV Regulation Framework and Regulation Analysis

A static GitHub Pages template for exploring automated-vehicle regulation across all 50 states.

Live site: https://xinyangdu0210.github.io/RAV-regulation/

Current release: Version 1.0 (September 2, 2026)

## Publish

1. Push this folder to a GitHub repository on the `main` branch.
2. Before the first workflow run, open **Settings → Pages** and select **GitHub Actions** under **Build and deployment → Source**.
3. Run the workflow again. It publishes `index.html`, `styles.css`, `script.js`, `assets/`, and `data/`.

## Refresh the data

The state profiles and map classifications use the November 30, 2026 workbook. Update the operating statutes, administrative rules and executive orders, driver requirements, insurance, commercial deployment, classification, and sources in `data/regulations.json` when a new workbook is available. Each state's `classification` is the workbook's Group A–E value, and workbook citations include a label and an optional URL.

The earlier workbook supplied the bill and act history for the regulation index and enactment chart. The PowerShell extractor reads that earlier workbook format. The original Office files are excluded from the public Pages artifact.
