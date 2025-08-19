# Order Status Webpage

This is a simple static webpage that shows order status for different clients and order numbers.

## How it works

- The page reads `client` and `order` from URL query parameters.
- Connects to Firebase Realtime Database to fetch order status.
- Updates the status every 5 seconds.

## Setup

1. Replace the Firebase config in `order.html` with your own project details.
2. Deploy to GitHub Pages or any static hosting.
3. Use URLs like: `https://yourdomain.com/order.html?client=CLIENT_NAME&order=ORDER_NUMBER`
