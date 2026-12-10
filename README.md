# LastCall Bites 🍽️

**Rescue tonight's surplus.** LastCall Bites is a marketplace where local hotels, restaurants, cafes and bakeries list their unsold food at a steep discount in the last hour of business, and customers reserve it for pickup instead of it going to waste.

**Live demo:** https://lastcall-bites.vercel.app/

---

## The Problem

Restaurants and bakeries throw away large amounts of good, unsold food at the end of every day. That food has already been cooked, the money is already spent, and the waste hurts both the vendor and the environment.

## The Solution

Vendors post their leftover items at a big discount. Customers browse what is available in their city, choose exactly which items and how many they want, and reserve a **pass**. They show the pass code at the counter within the pickup window, the vendor verifies it, and the food is handed over. Vendors recover some money, customers get cheap food, and less food is wasted.

---

## Features

### For customers
- **Sign up / log in** with a username, Gmail address and password
- **Browse by location**: filter surplus food by state and city
- **Per-item stock**: every item shows how many are left
- **Quantity stepper**: pick how many of each item you want with +/− buttons, capped at the available stock
- **Live pricing**: the total updates instantly as you change quantities
- **Itemized bill**: after reserving, a bill shows each item, its quantity, the subtotal and the grand total, along with your pass code
- **45-minute pass**: your order is held for 45 minutes
- **My Passes**: see all active passes, time left, and cancel if plans change
- **My History**: completed, expired and cancelled orders

### For vendors
- **Vendor accounts**: sign up as a vendor and link your account to your hotel or shop
- **Dashboard**: see your hotel details and total surplus items remaining
- **Verify pass**: enter the customer's pass code (e.g. `LCB-12345`) to confirm pickup and complete the order
- **Active pickups**: all orders currently waiting to be collected
- **Order history and logs**: filter by All, Active, Completed, Expired and Cancelled

### Stock handling
- Reserving a pass deducts stock **per item**
- Cancelling or letting a pass expire **returns the stock per item**

---

## Tech Stack

| Part | Technology |
|------|------------|
| Structure | HTML5 (single `index.html` file) |
| Styling | [Tailwind CSS](https://tailwindcss.com/) via CDN |
| Icons | [Font Awesome 6](https://fontawesome.com/) via CDN |
| Logic | Vanilla JavaScript |
| Data storage | Browser `localStorage` |
| Hosting | [Vercel](https://vercel.com/) |

There is **no build step, no npm and no backend**. The whole app is one file.

---

## Getting Started

### Run it locally

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Open `index.html` by double-clicking it, or right-click it in VS Code and choose **Open with Live Server** if you have the Live Server extension installed.

That's it. Because everything runs in the browser, there is nothing to install.

### Working on a feature safely

Create a branch so `main` (and the live site) stays untouched:

```bash
git checkout -b my-feature-name
```

Make your changes, test them locally, then commit and push the branch. Merge into `main` only when you are happy with it. Vercel redeploys automatically from `main`.

---

## How to Try the Demo

**As a customer**
1. Open the site, choose **Customer / User**, switch to **Sign Up** and create an account with a Gmail address
2. Select a state and city (for example Tamil Nadu → Vellore)
3. Use the +/− buttons on the items you want and watch the total change
4. Click **Reserve Pass** and note your pass code (like `LCB-48213`)
5. Open **My Passes** to see it, or **My History** later

**As a vendor** (use a different Gmail address, or a private window)
1. Choose **Hotel / Vendor**, switch to **Sign Up** and pick your hotel branch
2. On the dashboard, type the customer's pass code into **Verify Customer Pass**
3. The order moves to **Completed** and shows up in the history with its filters

---

## Project Structure

```
.
├── index.html     # The entire app: markup, styles and JavaScript
└── README.md
```

### Data model (simplified)

Hotels are stored in a nested object: state → city → list of hotels. Each hotel has its own list of items, and each item has its own stock.

```js
{
  "Tamil Nadu": {
    "Vellore": [
      {
        id: "tn_v1",
        name: "Darling Residency & Restaurant",
        items: [
          { name: "South Indian Buffet Thali", price: 40, orig: 200, qty: 5 }
        ],
        time: "9:30 PM - 10:30 PM",
        address: "Anna Salai, Vellore"
      }
    ]
  }
}
```

A reserved pass records the hotel, the itemized bill, the total price, creation time, expiry time and status (`ACTIVE`, `COMPLETED`, `EXPIRED` or `CANCELLED`).

---

## Known Limitations

This is a hackathon prototype, so some things are intentionally simplified:

- **No real backend.** All accounts, passes and stock live in each browser's `localStorage`, so data is not shared between devices. A vendor and a customer need to use the same browser for the demo flow to connect.
- **Passwords are stored in plain text** in `localStorage`. A real version needs a proper authentication service with hashed passwords.
- **Listings are sample data.** The hotels, items and prices are seeded demo entries, not real vendors.
- **No payments.** Customers pay at the counter when they collect the order.
- **Expiry is checked when the page runs**, not by a server, so it updates when the app is open and refreshed.

---

## Roadmap

Planned improvements:

- [ ] **Vendor-extendable pickup time**: vendors can add +10 or +15 minutes in the last minutes of a pass, and revive an order after it has expired
- [ ] **Vendor contact details** shown to customers on hotel cards and passes, with tap-to-call
- [ ] **Live ticking countdown** that starts the moment a pass is created
- [ ] **Real-time GPS**: use the customer's location to show nearby vendors and which ones are reachable for pickup within 20, 30 or more minutes
- [ ] **Pickup reminders**: popups when 15 and 10 minutes are left
- [ ] **Real backend and authentication** (for example Supabase or Firebase) so data is shared between customers and vendors
- [ ] **Vendor posting flow**: let vendors add and edit their own surplus listings
- [ ] **Impact stats**: show food saved and CO₂ avoided per order
- [ ] **Ratings and reviews** for vendors

---
