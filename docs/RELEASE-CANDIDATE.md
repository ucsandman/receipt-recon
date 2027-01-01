# Receipt Recon 0.2.0 · first GitHub release draft

Open [the app](https://receipt-recon.com/) and choose **Try it with sample data**.
Compare 40 transactions against the [15 planted problems](../sample-data/EXPECTED-FINDINGS.md).

- Read receipt PDFs locally with text extraction and OCR.
- Review policy exceptions alongside the source receipts. Check low-confidence scans by hand.
- Export the Excel audit workbook with transaction details and review decisions.

For a local copy, extract the source archive, run `npm run serve` from its root and open
[localhost:8080](http://localhost:8080). Use a local server so modules and WASM load.
The version follows the repository's development manifest. No npm package is required.
