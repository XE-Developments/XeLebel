XE Label Studio v4 — full editor + WP9529 web printing

Added editor tools:
Text, Icon, Barcode (Code 128/EAN-13/Code 39/ITF), QR, Picture upload, Scan from camera/photo where BarcodeDetector is supported, Date, Line, Shape, Serial Number, Excel/CSV import.
Alignment, center, lock/unlock, copy, rotate 90, undo, redo, revert, delete.
Align / Content-Coding / Style tabs and per-object properties.
Printer settings include model 9529, HT20pro label name, square/circle preview, fixed ruler, custom label length and 12mm head width, gap/continuous media, density and copies.
Original screenshot-derived HT20pro label artwork and default barcode are retained.

Deployment: host index.html on HTTPS and open in compatible Chrome. Web Bluetooth is not available from file:// URLs.
Important: BLE hardware print is not physically verified on the user's exact printer. Test a single label first. Excel import supports CSV and XLSX; the spreadsheet parser loads from a CDN.
