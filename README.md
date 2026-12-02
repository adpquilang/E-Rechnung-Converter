PDF zu XRechnung 3.0 Konverter (UBL 2.1 XML)

GitHub Repository Description (copy into GitHub "About"):

100% browser-based bulk PDF to XRechnung 3.0 (UBL 2.1 XML) converter for German public-sector invoices with automatic Leitweg-ID lookup, ISO 7064 Mod 97-10 validation, ZIP export, and Excel summary export.

Overview

PDF zu XRechnung 3.0 Konverter is a single-file, zero-backend web application that converts German PDF invoices in bulk into EN 16931 / KoSIT XRechnung 3.0 (UBL 2.1 XML) files.

All PDF parsing, Leitweg-ID validation, XML generation, ZIP packaging, and Excel exports run 100% locally in your browser—no invoice files are uploaded to any external server.

Key Features

Bulk PDF Processing: Drag and drop multiple PDF invoices at once (1 PDF = 1 invoice; recommended 50–200 PDFs per batch).

Visual Line Extraction & Mojibake Cleanup: Uses PDF.js to reconstruct visual lines by Y-coordinates, reads the recipient (Empfänger) strictly from Line 1, and automatically fixes broken UTF-8 umlauts (e.g., ÃŸ → ß, Ã¼ → ü).

Automatic Public Leitweg-ID Lookup (BT-10):

Reads the Leitweg-ID directly from the PDF text if printed.

Queries the live Peppol Directory API (scheme 0204).

Falls back to the built-in directory of German public authorities (cities, municipalities, and federal agencies).

ISO 7064 Modulo 97-10 Validation: Automatically verifies the check digit of every Leitweg-ID.

XRechnung 3.0 & BR-DE Pre-Flight Checks: Validates mandatory fields (BR-DE-5 contact name, BR-DE-6 phone, BR-DE-7 email, BR-DE-15 Leitweg-ID, BT-31 VAT ID, BT-84 IBAN, BT-1 invoice number, BT-2 date, and line-item totals).

Saved Seller Defaults: Store your company's sender details (Absenderdaten (Standard)) locally in the browser (localStorage) and apply them to all queued invoices with one click.

Interactive Invoice Editor: Review and edit extracted fields, order references (BT-13), payment terms (BT-20), line items, VAT rates, and view the raw PDF text.

Flexible Exports:

Bulk ZIP Export: Download all valid invoices as individual XRechnung 3.0 .xml files in one .zip archive.

Excel Export (.xlsx): Export the full queue table—including Leitweg-IDs, validation status, and numeric Net/VAT/Gross amounts—as an Excel spreadsheet (with automatic UTF-8 CSV fallback when offline).

Single XML Preview & Download: Inspect or copy the generated <ubl:Invoice> XML for any invoice.

How to Use

1. Configure Seller Defaults (One-Time Setup)

Click Absenderdaten (Standard) in the top-right header.

Enter your company name, address, VAT ID (BT-31), HRB (BT-30), endpoint scheme (9930 or EM), mandatory contact details (BR-DE-5/6/7), IBAN (BT-84), BIC (BT-86), and account holder (BT-85).

Click Speichern. Settings are saved locally in your browser.

2. Upload PDF Invoices (or Test Demo Mode)

Your own PDFs: Drag and drop your .pdf files onto the upload area or click PDF-Dateien auswählen.

Demo Mode: Click Beispielrechnungen laden (Demo) to test the full workflow with 3 sample German public-sector invoices.

3. Review Leitweg-IDs & Validation Status

Check the Konvertierungs-Warteschlange table:

Bereit (Green): All XRechnung 3.0 mandatory checks passed.

Prüfen (Amber): One or more mandatory fields need attention. Hover over the badge or click Bearbeiten to see the exact missing items.

Click Suchen / Ändern in the Leitweg-ID (BT-10) column—or Fehlende Leitweg-IDs suchen in the toolbar—to search the live Peppol Directory and built-in authority list.

Click Bearbeiten on any row to adjust fields, add/edit line items, or inspect Rohtext aus PDF anzeigen.

4. Export Your Files

Bulk XRechnung XMLs: Click Alle bereiten als ZIP herunterladen to download all ready invoices as a single .zip file.

Excel Summary Table: Click Tabelle als Excel (.xlsx) to download an Excel overview of all queued invoices and their Leitweg-IDs.

Single Invoice: Click XML-Vorschau to inspect/copy the XML, or click the download icon on a row for a single .xml file.

Deploying on GitHub Pages

Rename xrechnung_converter.html to index.html.

Upload index.html and this README.md to a Public GitHub repository (e.g., xrechnung-konverter).

Go to Settings → Pages.

Under Build and deployment, select Deploy from a branch, choose main and / (root), and click Save.

Your app will be live in about 1 minute at:

https://<your-username>.github.io/<repo-name>/

You can also run the app offline or internally on a shared drive by double-clicking index.html in Chrome, Edge, or Firefox (note: CDN libraries require an internet connection on load).

Technical Stack

Architecture: Single-file HTML5 + Vanilla JavaScript (no build step, no backend)

Styling: Tailwind CSS (CDN)

PDF Parsing: PDF.js v3.11.174

ZIP Packaging: JSZip v3.10.1

Excel Export: SheetJS (xlsx) v0.18.5

XML Standard: UBL 2.1 (urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_3.0)

Privacy & Disclaimer

Local Processing: PDF files are parsed exclusively in your browser memory. The only outbound network requests are optional search queries (authority names, not PDF files) sent to the public Peppol Directory API (directory.peppol.eu) when looking up a missing Leitweg-ID.

Leitweg-ID Verification: There is no single official central registry for all German Leitweg-IDs, and public authorities often use department-specific IDs. Always verify automatically retrieved Leitweg-IDs against the official purchase order (Bestellung) before submitting invoices.
