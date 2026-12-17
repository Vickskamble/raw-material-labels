# Raw Material Label System — GMP Edition

An offline-first Progressive Web App (PWA) for generating **pharmaceutical raw
material identification labels**. Scan or paste barcode data, and the app
creates clean, print-ready GMP labels with expiry checks and signature lines.

Designed for quality control and warehouse teams who need fast, consistent
labels without an internet connection.

---

## Features

- **Barcode / scan input** — scan any number of material barcodes in succession,
  or paste the data. Labels are generated automatically.
- **Auto field detection** – material code, material name, A.R. No., batch/lot,
  mfg date, expiry date, retest date, drum/package no., net qty, manufacturer,
  supplier and storage conditions.
- **URL extraction** – scan or paste an `https://` link and the page, JSON
  response or PDF is read in the background; matching material fields are
  filled automatically. Extracted values stay marked for verification until
  you confirm them.
- **Expiry & retest checks** — expired material gets an `EXPIRED` / `RETEST DUE`
  stamp, and near-expiry items are highlighted.
- **Fill missing data** — if a scan lacks code, name, batch or expiry, type it
  directly under that label and it becomes printable.
- **Standard label size** — 100 × 150 mm (4 × 6 in) by default, with true-to-size
  on-screen preview. A4, 100 × 100 mm and 100 × 75 mm also supported.
- **Auto-shrink text** — long names, addresses or storage conditions scale down
  automatically so nothing spills outside the label.
- **GMP signature block** — `Checked by` and `Reviewed by` signature lines.
- **Material status** — Quarantine, Approved, Rejected or Under test.
- **Settings** — company/plant name, footer note, near-expiry warning days and
  default status, all stored locally on the device.
- **Installable & offline** — install on desktop or tablet and keep working
  without internet.

---

## URL extraction

Scan or paste an `https://` link in the same input box. The app reads the
source in the background (no tab opens) and fills only fields it can prove from
explicit label/value pairs:

- **HTML pages** – tables, description lists, microdata, JSON-LD and
  `Label: value` text.
- **JSON APIs** – nested keys such as `materialCode`, `batchNo`, `expiryDate`.
- **PDF files** – text is extracted; the PDF reader is loaded on demand.

Extracted values are marked **URL DATA — VERIFY** and printing asks for
confirmation until the per-label **I verified** box is ticked. Fields the page
does not contain are listed as *not found*; nothing is invented, existing
values are not overwritten, and an `Approved` status on the page is never
applied automatically.

**Smart Consumer (GS1 India) links** such as
`https://smartconsumer.org.in/00/<SSCC>` or
`https://smartconsumer.org.in/01/<GTIN>/10/<batch>` are read through the site's
CORS-enabled trace API instead of the page HTML (the page itself is a
JavaScript app that blocks cross-origin reads). Product name, GTIN, batch,
mfg/expiry date, manufacturing location, SSCC, net weight and storage condition
are filled from the trace data. Plain product links (`/01/<GTIN>`) fill only
product name, GTIN and company, because a product page has no batch or expiry
data.

Limits of a static build: pages that block cross-origin requests (CORS), need a
login, or render data only with JavaScript cannot be read. This project has no
backend, so no proxy is included. Only `http`/`https` URLs are accepted;
localhost, private IPs and internal hostnames are blocked. Fetched content is
never executed or inserted into the page, requests time out after 15 s and
responses are capped at 5 MB. The source URL is shown on screen for
traceability but is not printed on the label.

---

## Label preview

The on-screen preview matches the printed output exactly, including the
selected physical label size.

---

## Quick start

1. Open the hosted app in Chrome or Edge.
2. Click **Install** (or the install icon in the address bar) to install it as
   an app.
3. Scan or paste material data into the input box.
4. Choose print size and material status.
5. Click **Print all labels**.

### Print settings

| Option | Paper | Margins | Scale |
|---|---|---|---|
| Standard label | 100 × 150 mm | None | 100% |
| A4 | A4 | Default / 10 mm | 100% |

---

## Privacy

All material data, settings and licence information stay on the device.
Nothing is uploaded to a server. The app works fully offline after the first
load. When you scan a URL, the browser fetches that page directly from the
site you named; the URL and any extracted values are kept in memory only and
are not saved to storage.

---

## Tech

- Single-file HTML, CSS and vanilla JavaScript
- Web App Manifest + Service Worker (offline cache)
- No build step; no dependencies at load time
- PDF text extraction loads pdf.js from CDN only when a PDF URL is read, so
  the core app stays fully offline

---

## Note

This tool helps produce labels but does not by itself certify GMP compliance.
The label content, approval workflow and records should be validated against
your company's SOPs and applicable regulatory requirements.

---

## Ownership

Proprietary software. All rights reserved.
