XE Label Studio v3 — WP9529 Web Bluetooth

DEPLOYMENT
1. Upload index.html to a static HTTPS host such as GitHub Pages or Netlify.
2. Open the HTTPS website in Chrome on Android.
3. Turn on the WP9529 printer and close iLabel and nRF Connect.
4. Tap Connect WP9529 and select the 9529#... device.
5. Enter the measured gap between your 50 mm labels. Do not guess this.
6. Print one label first. Check orientation, barcode readability, darkness and gap registration before a batch.

NOTES
- Web Bluetooth requires a secure context (HTTPS or localhost) and a compatible browser.
- The website loads JsBarcode and QRCode from public CDNs, so internet access is needed for those libraries.
- The printer protocol is based on the published WP9529 reverse-engineered documentation.
- This build has passed JavaScript syntax validation but has not been tested on the user's physical printer.
- The website cannot issue a separate automatic sensor calibration command; use the printer's feed/re-align button if label registration is lost.
