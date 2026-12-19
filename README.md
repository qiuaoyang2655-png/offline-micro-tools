# Offline Micro-Tools — Zero-Dependency Single-File Browser Utilities

[![Live Demos](https://img.shields.io/badge/Live%20Demos-Try%20Free%20Online-34d399?style=for-the-badge)](https://stunning-pixie-69caa5.netlify.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge)](./LICENSE)
[![Listed on 1c7 (62.7k★)](https://img.shields.io/badge/Listed%20on-1c7%20(62.7k★)-fbbf24?style=for-the-badge)](https://github.com/1c7/chinese-independent-developer)
[![Listed on awesome-local-first](https://img.shields.io/badge/Listed%20on-awesome--local--first-6366f1?style=for-the-badge)](https://github.com/alantriesagain/awesome-local-first)
[![3-in-1 Pro Bundle](https://img.shields.io/badge/3--in--1%20Pro%20Bundle-$16%20(Save%2050%25)-f59e0b?style=for-the-badge)](https://qiuaoyang.gumroad.com/l/offline-toolkit-bundle)

Three **single-file, zero-dependency, 100% client-side HTML utilities** with built-in **English / 中文** UI toggle — built during a transparent **$0-to-$100 in 7 Days** open-ledger experiment.

- **Zero backend servers** — no uploads, no cookies, no analytics, no accounts.
- **Zero build step or dependencies** — double-click any `.html` file locally or open it air-gapped with Wi-Fi off.
- **MIT-licensed Lite editions** included right here in this repo; optional one-time **Pro** editions fund the project (zero subscriptions).

---

## Quick Comparison

| Tool | Free MIT Lite (In This Repo) | Optional Pro Edition (One-Time) | Live Demo |
|---|---|---|---|
| **SheetForge** | RFC-4180 CSV/TSV parser, 1-file drop, trim/dedupe/strip currency, dynamic pivot bar chart, copy & UTF-8 BOM CSV export | Merge 1–50 CSV/TSV files, split 1 table into per-group UTF-8 BOM CSVs, JSON/pivot export + zero-dep Python CLI (`$12`) | [Try SheetForge](https://stunning-pixie-69caa5.netlify.app/tools/sheetforge-demo.html) |
| **Resume2Site** | Live resume editor, 4 accent presets, clean print-to-PDF layout, EN/中文 toggle | 4 designer themes (Minimal / Midnight Dev / Editorial / Bento), 1-click `<20KB` watermark-free `index.html` export, Base64 avatar, JSON backup (`$9`) | [Try Resume2Site](https://stunning-pixie-69caa5.netlify.app/tools/resume2site-demo.html) |
| **InvoiceForge** | Multi-currency invoice editor, auto tax, issue/due dates, crisp print-to-PDF, EN/中文 toggle | Unlimited line items, discounts, 7 currencies, Invoice/Quote/Receipt modes, custom logo, 4 themes, PAID/UNPAID stamps, client book & CSV ledger (`$11`) | [Try InvoiceForge](https://stunning-pixie-69caa5.netlify.app/tools/invoiceforge-demo.html) |

> **Want all 3 Pro tools?** Grab the **3-in-1 Offline Toolkit Bundle** (`$32` value) for **`$16` one-time (Save 50%)**: https://qiuaoyang.gumroad.com/l/offline-toolkit-bundle

---

## 1. SheetForge — RFC-4180 CSV/TSV Cleaner, Deduplicator & Pivot Tool

![SheetForge Pro Cover](./sheetforge-cover.jpg)

- **Try Free Online:** https://stunning-pixie-69caa5.netlify.app/tools/sheetforge-demo.html
- **MIT Source:** [`sheetforge-lite.html`](./sheetforge-lite.html)
- **Product Hunt (Live Dec 16, 2026):** https://www.producthunt.com/products/sheetforge?launch=sheetforge
- **Pro Edition (`$12` one-time):** https://qiuaoyang.gumroad.com/l/sheetforge-pro

Handles quoted commas (`"$1,149.00"`), escaped quotes (`""`), CRLF/LF, and tab-separated TSV files directly inside your browser — then copies or downloads an Excel-safe **UTF-8 BOM** CSV without ever uploading your data.

---

## 2. Resume2Site — Resume Builder & Personal Website + ATS PDF

![Resume2Site Pro Cover](./resume2site-cover.jpg)

- **Try Free Online:** https://stunning-pixie-69caa5.netlify.app/tools/resume2site-demo.html
- **MIT Source:** [`resume2site-lite.html`](./resume2site-lite.html)
- **Pro Edition (`$9` one-time):** https://qiuaoyang.gumroad.com/l/resume2site-pro

---

## 3. InvoiceForge — 100% Offline Freelance Invoice & Quote Generator

![InvoiceForge Pro Cover](./invoiceforge-cover.jpg)

- **Try Free Online:** https://stunning-pixie-69caa5.netlify.app/tools/invoiceforge-demo.html
- **MIT Source:** [`invoiceforge-lite.html`](./invoiceforge-lite.html)
- **Product Hunt (Dec 18, 2026):** https://www.producthunt.com/products/invoiceforge-4?launch=invoiceforge-4
- **Pro Edition (`$11` one-time):** https://qiuaoyang.gumroad.com/l/invoiceforge-pro

---

## Usage (Zero Install)

```bash
git clone https://github.com/qiuaoyang2655-png/offline-micro-tools.git
cd offline-micro-tools
# Open any tool directly in your browser (works completely offline):
# sheetforge-lite.html | resume2site-lite.html | invoiceforge-lite.html
```

Or click any live demo link above — everything runs strictly in client-side JavaScript.

## Quick Single-Task Offline Pages (Zero Uploads)

- [Remove Duplicate Rows from CSV Offline](https://stunning-pixie-69caa5.netlify.app/tools/remove-duplicate-csv-rows-offline.html) — dedupe by exact row or key column (`Email`, `Order_ID`)
- [Merge CSV Files Offline (Browser + Python)](https://stunning-pixie-69caa5.netlify.app/tools/merge-csv-files-offline.html) — merge up to 3 CSV/TSV files in-browser + two-pass Python script (`skipinitialspace=True`)
- [Split a CSV File by Column Offline](https://stunning-pixie-69caa5.netlify.app/tools/split-csv-by-column-offline.html) — split into separate Excel-safe CSVs per region/client/rep
- [Fix Garbled CSV Characters in Excel Offline](https://stunning-pixie-69caa5.netlify.app/tools/fix-csv-utf8-excel-offline.html) — decode UTF-8 / Windows-1252 / GB18030 / Shift-JIS and add Excel UTF-8 BOM
- [Convert Resume to Single-File HTML Website + PDF Offline](https://stunning-pixie-69caa5.netlify.app/tools/resume-to-html-website-offline.html) — 30-second free hosting guide
- [Free Offline Invoice PDF Generator](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-invoice-pdf.html) — no signup, no uploads, multi-currency
- [Free Offline Freelance Quote & Estimate PDF Generator](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-quote-generator.html) — discounts, tax math, validity dates, crisp A4/Letter PDF

## Follow the Live Experiment

- **Live Open Ledger & Tracker:** https://stunning-pixie-69caa5.netlify.app
- **Unfiltered Build Logs:** [Dev.to](https://dev.to/fastshiplab) · [Hashnode](https://fastshiplab.hashnode.dev)
- **Gumroad Storefront:** https://qiuaoyang.gumroad.com

## License

The Lite tools in this repository (`sheetforge-lite.html`, `resume2site-lite.html`, `invoiceforge-lite.html`) are licensed under the [MIT License](./LICENSE).
