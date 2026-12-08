# HTML / JS SDK for Tpay Payment Gateway

Official HTML & JavaScript integration samples for Tpay Checkout (UPI, QR, cards, netbanking, and crypto).

## Included Files

- `example.html` — Hosted Checkout (`POST https://api.21t.cc/payment-form`)
- `example-js-samepage-checkout.html` — Embedded Same-Page JS Checkout modal (`checkout.js`)
- `checkout.js` / `checkout.css` — Tpay Checkout loader script and styles

## Get Your API Credentials

Obtain your **Merchant Key ID** (Live or Test) and **API / IPN Secret** from:
https://21t.cc/payment-gateway/apis/apikey

## Quick Start

### Option A: Hosted Checkout (`example.html`)
1. Open `example.html` and replace `YOUR_MERCHANT_KEY_ID` in `merchant_id` with your Key ID.
2. Update `order_id`, `amount`, `currency`, and your `return_url`, `cancel_url`, and `notify_url` endpoints.
3. Submit the HTML form (`POST https://api.21t.cc/payment-form`) to redirect the customer to Tpay Checkout.

### Option B: Same-Page JS Checkout (`example-js-samepage-checkout.html`)
1. Include `https://api.21t.cc/form/jquery.js` and `https://api.21t.cc/form/checkout.js` on your checkout page.
2. Replace `merchant_id` (`admin`) with your Key ID and pass `order_id`, `amount` (decimal for `INR`, minor units x100 for other currencies), and `currency`.
3. Set `test_mode` to `1` for test mode or `0` for live mode.
4. On completion, verify the payment signature on your backend via `POST https://api.21t.cc/payment-verify` or `GET https://api.21t.cc/api/v1/orders/{order_id}` before fulfilling the order.

## Support

Visit [https://21t.cc/support](https://21t.cc/support) or [https://21t.cc](https://21t.cc) for documentation and support.
