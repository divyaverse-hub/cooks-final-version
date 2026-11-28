# Cooks — Restaurant Discovery & Reservation Demo

A responsive restaurant discovery, menu, cart and table-reservation frontend built with vanilla HTML, CSS and JavaScript.

## Files
- `index.html` — page structure
- `style.css` — responsive styling
- `script.js` — sample restaurant data and interactions

## Run locally
1. Extract the `cooks.zip` folder.
2. Open the `cooks` folder in VS Code or Antigravity.
3. Open `index.html` with Live Server, or use any static local server.
4. The homepage should open directly at the root URL.

## Demo features
- City selection and restaurant search/filter/sort
- Restaurant menus and add-to-cart
- Food-order checkout with simulated UPI, card and cash-on-delivery options
- Table-reservation checkout with simulated UPI, card and pay-at-restaurant options (₹199 demo reservation fee)
- Order and booking confirmation references and payment-method history
- Demo table reservations and cancellation
- Browser-local demo account, profile and logout
- Local review submission
- `localStorage` persistence

## Important limitations
This is a frontend student demo. Restaurant listings and reviews are sample content. Login is browser-local only. The demo OTP is not connected to SMS/email. Reservations and orders are not sent to restaurants. Payments are simulated only: no money is charged, no real card or UPI details should be entered, and the ₹199 table reservation fee is a prototype value. Images are loaded from Unsplash and require an internet connection.

## Reset demo data
Clear this site's localStorage in browser developer tools, or clear site data for the local server.
