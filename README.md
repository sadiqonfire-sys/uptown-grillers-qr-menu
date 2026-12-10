# Uptown Grillers – QR Menu and Order System

A QR-code restaurant ordering system.

## How it works

- **Customers** scan a table QR code, browse the menu, add items to the cart and place an order.
- **The kitchen/owner dashboard** (`#kitchen`) shows every order live with its table number, so staff know where to serve it. Staff move each order through New, Preparing, Ready and Served.
- Orders are saved in a Firebase Firestore database, so they are not lost when a page is refreshed.
- The dashboard is protected by an owner login (Firebase Authentication). Customers can place orders but cannot read them.

## Links

- Customer page: `https://sadiqonfire-sys.github.io/uptown-grillers-qr-menu/#table-1` (change the number for each table)
- Owner dashboard: `https://sadiqonfire-sys.github.io/uptown-grillers-qr-menu/#kitchen`

## Built with

HTML, CSS and JavaScript, hosted on GitHub Pages, with Firebase (Firestore and Authentication) as the backend.

## Status

Working demo. Planned next steps: a custom domain, menu editing for the owner, and a daily sales summary.
