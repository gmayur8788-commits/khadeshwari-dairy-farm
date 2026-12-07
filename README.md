# khadeshwari-dairy-farm

# Khadeshwari Dairy Farm (खडेश्वरी डेअरी फार्म)

A fast, mobile-friendly pre-order website for a home dairy business. Customers pick fresh buffalo milk and dairy products, pay an advance (or pay on delivery) and place an order. Every order lands in the owner's Google Sheet and email.

It is a **single static file** (`index.html`) with no build step, no framework and no server. It can be hosted for free.

> Tagline: *गोठ्यापासून ग्राहकापर्यंत* ("from the barn to the customer")

---

## Features

**For customers**
- Product cards with photos, price and quantity controls (2 per row on phones, up to 4 on laptops)
- Quantity updates the weight/volume and price together (for example 3 x 500 g curd shows 1.5 kg)
- Order summary with plus, minus and cancel buttons for every item, plus "Cancel entire order"
- Delivery details form: name, mobile, alternate number, address, landmark, pincode, date and slot
- Details are remembered on the customer's own phone for the next order (can be switched off)
- Payment choices: 50% advance by UPI, full payment by UPI, or pay on delivery
- UPI QR code and "Pay with UPI app" button, with a 12-digit UTR (reference number) required before an online order can be placed
- Order receipt (Total, Paid, Remaining) that downloads automatically as an image
- "My orders" history with an "Order again" button
- WhatsApp chat button and "send order details on WhatsApp" option

**For the owner**
- Every order is saved as a new row in a Google Sheet (private, only the owner can see it)
- Email notification for each new order
- Columns for Total, Advance Paid and Remaining, plus a Status dropdown (New, Confirmed, Payment received, Out for delivery, Delivered, Cancelled) with colour coding
- A "Reply" link per order that opens WhatsApp with a ready message (received, confirmed, out for delivery or thank you) containing the order details

---

## How it works

```
Customer's browser (index.html)
        |
        |  order data (JSON)
        v
Google Apps Script web app  --->  Google Sheet (orders)
                            --->  Email to the owner
```

- The website is plain HTML, CSS and JavaScript.
- Orders are sent to a Google Apps Script web app that writes to the Sheet and sends the email.
- UPI payments go **directly** to the owner's UPI ID. There is no payment gateway, so there are no gateway charges.
- Customer history and saved details live in the customer's own browser (`localStorage`). Nothing is stored on a server by the website itself.

---

## Project structure

```
.
├── index.html     # the whole website (HTML, CSS, JS and product photos embedded)
├── logo.svg       # standalone logo (name wordmark)
├── images/        # optional: product photos (buf.jpg, curd.jpg, taak.jpg, paneer.jpg, ghee.jpg, khawa.jpg, shri.jpg)
└── README.md
```

Product photos are embedded inside `index.html`, so the site works even if only that one file is uploaded.

---

## Configuration

Open `index.html` and find the `CFG` block near the bottom of the file.

| Setting | What it is |
|---|---|
| `whatsapp` | WhatsApp number with country code, no plus sign |
| `upiPrefill` | `true` fills the amount into the QR. Set `false` if GPay/PhonePe decline the payment |
| `upiId` | The UPI ID that receives payments |
| `payeeName` | Name shown in the UPI app |
| `sheetUrl` | Web app URL of the Google Apps Script |
| `web3formsKey` | Optional. Free key from web3forms.com for email-only order alerts |
| `phoneShown` and `area` | Contact details shown in the footer |

### Products and prices

Edit the `PRODUCTS` list:

```js
{id:"paneer", n:"Paneer", u:"250 g", a:250, k:"g", p:110, e:"🧀"}
```

- `n` name, `u` label of one unit, `p` price of one unit
- `a` and `k` set how the total weight or volume is shown (`k` is `"g"` or `"L"`)
- `e` is the emoji shown if no photo is available

---

## Google Sheet and Apps Script setup

1. Create a Google Sheet.
2. Open **Extensions, Apps Script** and paste the order script (it writes each order into the Sheet, adds the Remaining and Reply formulas and sends the email).
3. Run the one-time functions `authorize` and `resetSheet` from the Apps Script editor.
4. Click **Deploy, New deployment, Web app**. Set **Execute as: Me** and **Who has access: Anyone**.
5. Copy the Web app URL into `sheetUrl` in `index.html`.
6. After every later change to the script, use **Deploy, Manage deployments, pencil icon, New version, Deploy** so the URL stays the same.

The script finds each value by its **column heading**, so the order of the Sheet columns can be changed freely. Do not rename the headings.

---

## Deployment (free)

The site is static, so any static host works. It currently runs on Cloudflare (Workers and Pages). To deploy:

1. Upload `index.html` (the file name must be exactly `index.html`).
2. Open the link the host gives you.
3. For updates, upload the new `index.html` again.

GitHub Pages also works: **Settings, Pages, Deploy from a branch, main, / (root)**.

---

## Privacy and security notes

- Never put the Google Sheet link or its ID in this repository. Customer names, addresses and phone numbers are stored there.
- Keep the Sheet private (**General access: Restricted**).
- The Apps Script URL and the UPI ID are visible in the page source of any website like this. The script only accepts new orders; it does not return any data.
- The website never asks for card numbers, PINs or OTPs.

---

## Limitations

- A static site cannot confirm that a UPI payment was received. The customer enters the UTR number and the owner verifies the payment in the UPI app, then sets the Status in the Sheet.
- UPI apps may decline payments to a personal UPI ID when the amount is pre-filled. Set `upiPrefill:false` in that case.
- The WhatsApp message is prepared automatically but the owner taps Send. Fully automatic WhatsApp messages need the paid WhatsApp Business API.
- Order history and saved details only exist on the customer's own device and browser.

---

## Built with

- HTML, CSS and vanilla JavaScript
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) for the UPI QR code
- Google Fonts (Fraunces and Mukta)
- Google Apps Script and Google Sheets

---

## Contact

**Khadeshwari Dairy Farm**
Order on the website or message on WhatsApp.
