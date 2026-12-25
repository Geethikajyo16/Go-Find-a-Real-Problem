# Payment record

A small prototype of a digital payment notebook for small shops. It is one HTML file, free to run, with no API keys or installs.

## Features
- Add a payment entry (customer, amount, date, UPI or cash, paid or pending, remarks)
- Search by customer name and see the pending total
- Mark entries paid or pending, and delete entries

## Run it
Open `index.html` in a browser, or open this folder in VS Code and use the free Live Server extension.

## Publish with GitHub Pages
Settings > Pages > Deploy from a branch > `main` and `/ (root)` > Save.

## Limits
- Entries are stored unencrypted in the browser. There is no login, backup or sync.
- It does not verify payments. Never enter a UPI PIN, OTP or password.
- Use made-up data while testing, and keep your notebook.

## Status
Not yet tried by shop owners.
