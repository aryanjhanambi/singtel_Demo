# Singtel AI Pass Demo

**A self-contained, simulated AI Pass redemption flow.**

The first page accepts a nonempty demo voucher and shows a confirmation state. **Continue** opens a local tool-entitlement page with sample codes and simulated redemption buttons. The pages label the experience as a demo.

## Run locally

From the repository root, with Python 3 installed:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000). Enter sample text in the voucher form, continue to the tool page, and try a demo redemption button.

## Pages

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Demo voucher form and confirmation |
| [`ai-pass.html`](ai-pass.html) | Simulated tool entitlements and redemption interactions |

HTML, CSS, and JavaScript are contained in the two files. There are no runtime dependencies, credentials, or build steps. The flow simulates redemption entirely in the browser; it does not activate real subscriptions.
