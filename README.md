# DiamondCrafts Printing House – Invoice Generator

A simple, no-backend web app that generates an A4 invoice for DiamondCrafts Printing House.

## Features
- Live invoice preview that updates as you type
- Fixed shop details (name, email, address, contact, logo); editable customer, items (qty × price auto-totals), delivery fee
- Down payment: none / 50% of total / custom amount; balance is computed automatically
- Payment method dropdown (GCash or Bank transfer): the matching QR code (`qr-gcash.jpg` / `qr-bank.jpg`) appears on the invoice
- Upload a signature image (or type a signature)
- **Print / Save as PDF** (A4) and **Download PNG**
- Your entries are saved in your browser (localStorage); "Reset all" restores defaults

## Run locally
Just open `index.html` in a browser. No build step.

## Publish on GitHub Pages
1. Create a repository and upload `index.html`, `style.css`, `script.js`, `logo.png`, `qr-gcash.jpg`, `qr-bank.jpg`, `README.md`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/<repo-name>/`.

## Tips
- Start an item description with a space (e.g. ` with Matte Finish`) to indent it as a sub-line.
- In the notice text, wrap words in `**double asterisks**` to make them red and bold.
- For best print results, in the print dialog set margins to **None** and enable **Background graphics**.
- Fonts (Google Fonts) and PNG export (html2canvas) load from CDNs, so an internet connection is needed for those.
- Privacy: everything stays in the browser; nothing is uploaded anywhere. Note that the QR/phone details you enter are visible on invoices you share.
