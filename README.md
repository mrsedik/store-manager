# Store Manager — POS, Inventory and Reports

A complete shop system in one web app: cashier, stock, purchases, returns, customers, staff permissions and reports.

It runs in the browser on a phone, tablet or laptop, installs to the home screen, and keeps working with no internet and no server. The interface is Arabic and right-to-left, with 80 mm thermal receipts.

![Cashier screen](screenshots/01-pos-screen.png)

**Live app:** https://mrsedik.github.io/store-app/

**Try the demo:** https://mrsedik.github.io/store-demo/ — opens with a sample shop already filled in (items, stock, purchases, invoices), no activation screen. Demo login: `admin` / `demo1234`.

## The problem it solves

Small shops usually run on paper: a notebook for sales, memory for stock, and a calculator at the end of the month. Off-the-shelf systems need a Windows machine, a server, a monthly subscription, or a trained operator.

This app needs none of that. Open the link, create the owner account, start selling. Everything is stored on the device itself (IndexedDB), so there is no hosting bill, no database to maintain, and no internet needed after the first load. Backup is one JSON file.

## Who it is for

- **Kiosk or small grocery** — simple mode: cashier, items, one daily report.
- **Supermarket or pharmacy** — advanced mode: expiry dates, supplier balances, purchase invoices, returns, per-user permissions, CSV exports.

Both modes share the same data. Switching is a setting, not a migration.

## Features

### Selling
- Barcode scan with the phone camera, a typed barcode, or picking the item by name.
- Quantity edit, discount (permission controlled), live total.
- Cash sale, or credit sale charged to a customer account.
- Sequential invoice numbers, with stock deducted automatically.
- 80 mm thermal receipt with a print preview before printing.

![Receipt preview](screenshots/02-receipt-preview.png)

### Items and stock
- Add, edit and delete items: name, barcode, unit, quantity, purchase price, sale price, low-stock threshold, expiry date.
- Duplicate barcodes are rejected.
- Fast stocktake: edit quantities straight in the table, and every change is written to the movement log.
- Stock value at cost and at sale price, with expected profit.
- Alerts for out of stock, running low, expiring soon, and expired.

![Inventory](screenshots/04-inventory.png)

### Purchases and suppliers
- Record a supplier purchase invoice with items, quantities, purchase prices and expiry dates.
- Quantities are added to stock automatically and the purchase price is updated to the latest one.
- Paid or credit per invoice, with a running supplier balance and payment records.

### Returns
- **Sales return**: quantities go back to stock and the amount is deducted from the customer account.
- **Purchase return**: deducted from stock and from what is owed to the supplier.
- Every return is linked to its original invoice.

### Customers
- Name, phone, notes.
- Purchase, return and payment history in one statement.
- Simple credit: who owes what, and payment collection.

### Reports
- Any date range, with shortcuts for today, yesterday, last 7 days, this month and all time.
- Net sales, cost of goods, profit, margin, invoice count, average invoice, units sold.
- Purchases and returns for the period.
- Top selling items, and sales day by day against purchases.
- CSV export for invoices, items, daily totals, stocktake, purchases, returns and customers (UTF-8 with BOM, so Arabic opens correctly in Excel).

![Reports](screenshots/03-reports.png)

### Users and permissions
Three ready roles:

| Permission | Manager | Accountant | Cashier |
|---|---|---|---|
| Sell | yes | no | yes |
| Discount | yes | no | no |
| Sales return | yes | yes | no |
| View items | yes | yes | yes |
| Add or edit items, change prices | yes | no | no |
| Stock and stocktake | yes | yes | no |
| Purchases and suppliers | yes | view only | no |
| Customers and collection | yes | view only | view only |
| Reports and export | yes | yes | no |
| Movement log | yes | yes | no |
| Users and settings | yes | no | no |

Every permission can also be set per user, one by one. A movement log records who did what and when: sales, purchases, returns, item edits, stocktakes, user changes, settings and logins.

### Web app (PWA)
- Add to home screen on Android (Chrome) and iPhone (Safari).
- Opens offline after the first load.
- Camera barcode scanning uses the browser's own `BarcodeDetector`, so no external service is involved.

## Getting started

1. Open https://mrsedik.github.io/store-app/ on the device you will use.
2. First run asks for the shop name, your name, a login and a password. That creates the manager account.
3. Add items from **الأصناف** (Items), or import a backup file from **الإعدادات** (Settings).
4. Sell from **بيع** (Sell). The receipt prints from the browser.

On a phone: open the browser menu and choose **Add to Home screen** to get an app icon that works offline.

## Trial and activation

- 7 day trial from the first launch, limited to 50 items and 100 invoices.
- When the trial ends, an activation screen asks for a code. Data is kept.
- An activation code removes the limits.

## Backup and data

Settings, Backup:
- **Download a copy (JSON)**: items, invoices, purchases, returns, customers, suppliers, payments, users, settings and the movement log.
- **Import a copy**: replaces the current data.

Data lives in the browser on that device. Changing device or clearing browser data means restoring from a backup file.

## Built with

Plain HTML, CSS and JavaScript. No framework, no backend, no external service. IndexedDB for storage, a Service Worker for offline, and a web app manifest for installation. The whole app is static files that can be hosted on any static host, including the shop's own machine on the local network.

## Roadmap

- Server-side licence check and a customer admin panel.
- Direct printing to Bluetooth ESC/POS printers.
- Multiple branches with transfers between them.
- Several barcodes per item, with different prices per unit (box, carton).
- VAT and e-invoicing fields.
- Android and iOS builds from the same code (Capacitor).
- Automatic cloud backup.
- WhatsApp invoice messages to customers.

## Buy or license

The app is licensed per shop with an activation code.

<!-- TODO before publishing: add the price, what the buyer receives (hosting help, setup, support period) and a contact email or WhatsApp number. -->
- Contact: [Mohamed Sedik on LinkedIn](https://www.linkedin.com/in/mohamed-sedik-68984b297/)

## License

Proprietary. The application source is not published and is not included in this repository.
