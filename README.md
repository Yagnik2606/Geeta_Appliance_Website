# Geeta Appliances — B2B & OEM Cookware Manufacturing Portal

Official digital catalog, live die-tooling availability tracker, and bulk OEM inquiry portal for **Geeta Appliances**, located in Khadki, Pardi, Dist. Valsad, Gujarat, India.

## Features
- **Live Die & Size Matrix (14 CM – 28 CM):** Real-time tooling availability (`DIES ARE READY`, `DIES ARE WIP - 10/30 DAYS`, or `NOT POSSIBLE AS OF NOW`) synced directly from Google Sheets.
- **Zero-Backend Architecture:** Powered by a published Google Sheet CSV feed (via PapaParse) with a built-in offline fallback dataset.
- **Automated B2B Lead Capture:** Bulk quote form routes inquiries directly into a Google Sheet tab (`Inquiries`) via Google Apps Script and generates one-click pre-filled WhatsApp summaries.
- **Mobile-First Industrial UI:** Designed for kitchenware brand owners, exporters, wholesalers, and HoReCa buyers.

## Project Structure
```text
├── index.html   # Complete single-file application (HTML, Tailwind CSS, & JS)
└── README.md    # Setup & Google Sheets integration documentation
