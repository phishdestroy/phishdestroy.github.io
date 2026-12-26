---
name: audit-pdf-redaction
description: Check a PDF for failed redaction offline - text left under black boxes, hidden layers, leaking metadata, outdated PDF software and signature problems - with the PDFWitness command-line tool.
---

# Audit PDF redaction

PDFWitness runs locally and makes no network requests. Never upload the PDF to an online service: it may contain personal data.

1. Download `pdfwitness-cli-*.zip` and `SHA256SUMS.txt` from `https://github.com/phishdestroy/taylor-wessing-data-breach-toolkit/releases/latest` and compare the checksum before use.
2. Install the dependency: `pip install pymupdf`.
3. Audit a file or a folder: `python pdfwitness.py exhibit.pdf --json report.json`.
4. To gate a pipeline, add `--fail-on any`: exit code 0 means no findings, 2 means a violation.
5. To produce a safe copy: `python pdfwitness.py exhibit.pdf --true-redact exhibit.REDACTED_CLEAN.pdf`, then audit the copy again.

Report page numbers and finding types. Do not repeat recovered personal data in the answer. A software version string shows which library wrote the file; it does not prove that a computer was unpatched or exploited.

People without Python can use the browser version: `https://phishdestroy.github.io/taylor-wessing-data-breach-toolkit/`.
