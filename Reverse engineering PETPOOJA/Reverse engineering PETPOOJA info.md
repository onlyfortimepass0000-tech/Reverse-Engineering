# Reverse engineering PETPOOJA: findings

Date: 23 Dec 2026. Target: Petpooja, the restaurant billing (POS) platform.

**Method.** Public material only: every English product page on petpooja.com, selected blog guides, one Petpooja product webinar (auto transcript), the public login page of `billing.petpooja.com` with its scripts and headers, Google Play listings, the trust portal, job posts, press, and a third-party mirror of the partner API spec (the official docs page stayed down). No account, no login, no call to any Petpooja API.

**Not done on purpose.** The Android and desktop apps were **not decompiled**: Petpooja's terms forbid reverse engineering. So code, database design and the calls the apps make are not covered.

**Tags.** `[SEEN]` read directly. `[INFERRED]` my reading of the evidence. `[CLAIM]` Petpooja's own number, not checked. `[3RD-PARTY]` press or a mirror. `[OLD]` from the webinar, likely 2021-22 judging by its client count. `[UNKNOWN]` not established.

---

## 0. One-paragraph summary

Petpooja is the billing counter of Indian restaurants. A POS with an offline mode sits at the centre; every order, from the table, the counter, a kiosk, a QR code, Swiggy or Zomato, goes through it. Around that core it sells inventory, a marketplace of add-ons (kitchen screen, waiter app, kiosk, loyalty, marketing, payments, loans, hardware) and now payroll, tasks and GST invoicing. The moat is not the screens. It is the **integrations, offline billing, hardware support and the sales and support force**.

---

## 1. The company

| | |
|---|---|
| Legal name | Prayosha Food Services Pvt. Ltd. `[SEEN]` |
| Base | Ahmedabad |
| Founders | Parthiv Patel (CEO), Apurv Patel (CSO) |
| History `[SEEN]` | 2011 started as a B2B food-delivery idea; 2013 cloud POS; 2017 offline mode; 2020 UAE and South Africa; 2023 Payroll; 2024 Tasks; 2025 Invoice |
| Staff | "1000+" `[CLAIM]` |
| Funding | Series C of ₹137 crore led by Dharana Capital, Sept 2025; about ₹185 crore in total `[3RD-PARTY]` |
| Revenue | About ₹102 crore in FY25 `[3RD-PARTY, one aggregator, unverified]` |
| Scale | Own pages say 52,000+, 75,000+, 1,00,000+, 1,20,000+ and 1,50,000+; also "60 lakh+ bills a day" `[CLAIM, inconsistent]` |
| Countries | India, UAE, South Africa; pages also for Singapore, Malaysia, Thailand, US, Canada |

---

## 2. Money

### 2.1 How a restaurant is priced
Two choices, billed **per outlet per year** `[SEEN]`:

1. **Build** (which POS app, section 4).
2. **Tier** on top:
   - *Basic:* whatever the build includes.
   - *Growth:* adds marketplace services (on Electron and Local, pick any five; Android and Lite get what their build supports).
   - *Scale:* every service that build can reach.

- To a US visitor the pricing page shows **Core $50, Growth $95, Scale $135** a month, billed yearly.
- **Rupee prices are not published.** An older webinar mentions a basic bundle of about ₹10,000 a year (about ₹800 a month) `[OLD]`.
- **No free trial** of the POS; a demo is the way to see it.

### 2.2 Other income
Add-ons, hardware (printers, terminals, kiosks, calling devices), "Petpooja Pay" and "Petpooja GO" (POS on a Paytm device), loan partners `[INFERRED: referral income]`, ads and influencer services inside Marketing Manager, and the other software (Attendo, Stepwise, Invoice).

### 2.3 Reseller program `[SEEN]`
Register, refer a restaurant, earn **15%** on the sale, paid 10 to 12 days after onboarding. Needs Aadhaar, PAN, cancelled cheque, email, business details and GST number. Existing users get ₹500 per referral. Whether 15% repeats on renewal is `[UNKNOWN]`.

### 2.4 Contract terms worth knowing `[SEEN]`
- SLA: **99.5% monthly uptime** target; escalation: support (reply in 12 business hours), General Manager (24), Vice President. Only the support email counts.
- Fees are paid in advance and are non-refundable unless agreed in writing (the policy page is labelled for customers outside India).

---

## 3. Product family

| Product | What it is |
|---|---|
| POSS (four builds) | Billing, section 4 |
| Merchant app | Owner's live sales view; 5 lakh+ downloads, 4.8 stars from 27,200 ratings |
| Captain app | Table-side ordering |
| Kitchen display, Token display, Kiosk, Scan and order, Calling device, Digital display | Front and back of house add-ons |
| Table Reservation Manager | Bookings |
| Purchase Manager | Buying and price comparison |
| Petpooja Purchase | Reads vendor invoices and syncs to Tally or ERP |
| Marketing Manager | Campaigns, ads, loyalty, reviews |
| Tweetoo | Food marketing graphics app `[OLD]` |
| Invoice and Invoice POS | GST billing for retail and B2B |
| Attendo (was Payroll) | Attendance hardware plus payroll; claims 40,000+ businesses; now on attendohr.com |
| Stepwise (was Tasks) | Checklists with photo proof, AI checking, geofencing, WhatsApp reminders |

---

## 4. The four POS builds `[SEEN, Petpooja's July 2026 guide]`

| | Lite | Android POS | Local | Electron |
|---|---|---|---|---|
| Runs on | Any Android phone | Android 7"+ or all-in-one | PC plus a local server | PC, laptop, terminal |
| Data lives | Cloud | Cloud | **Your own server** | Cloud |
| Offline billing | No | 5 days | 5 days | 5 days |
| Multiple terminals and outlets | No | No | Yes | Yes |
| Tables | No | Basic | Full | Full |
| Inventory | No | Partial | Offline stock only | Full (purchase, recipes, wastage) |
| Captain app and kitchen screen | No | No | Yes | Yes |
| Delivery apps | Zomato, Swiggy + 4 | Most | Zomato, Swiggy + more | All 15+ |
| Tally sync | No | Yes | No | Yes |
| Best for | One takeaway counter | Small cafe | Owners who want data on site | Most restaurants and chains |

Menu structure and cloud account are shared, so moving up is a licence change, not a fresh install (except into Local, which is a fresh setup).

### 4.1 How "Local" works
- A **Bridge Server** with its own database runs on a Windows 11+ computer in the outlet (i5 or i7, SSD required, UPS). Guidance: up to 25 outlets on i5 with 8 GB; 25 to 50 on i7 with 16 GB+.
- One **Master Billing Station** connects to it; other counters, kitchen screen and captain devices connect through the master over the outlet's own network (port 7000). The POS app runs on Windows or Mac.
- **Stays on site:** bills, KOTs, reports. **Comes down from the cloud:** menu, settings, Zomato and Swiggy orders.
- Scheduled backups daily, weekly or monthly to the owner's own drive.
- **Missing on Local:** Petpooja Loyalty, WhatsApp CRM, Dynamic Reports.
- Petpooja also says you can see sales from your phone. How that works if data stays on site is `[UNKNOWN]`.

---

## 5. Module by module

### 5.1 Billing
- 3-click bill; quick bill by item name or short code; barcode; touchscreen or keyboard.
- Split bill, merge tables, part payments, dues, advance orders.
- Custom bill format with logo and dynamic UPI QR; e-bill to the customer's phone; item names in local languages (18+ Indian languages).
- Tables grouped into areas, each with its own menu and tax rates; colour-coded status (free, seated, billed, blocked).
- One master with several billing counters; **a separate KOT printer per kitchen station**.
- Screen locks after 10 to 15 minutes idle `[OLD]`.

### 5.2 Discounts `[OLD]`
- Coupon codes limited by date and time window, category or item, order type, and a maximum discount.
- Open percentage discounts only for staff given that right.
- Tag a customer as "favourite" and they get a set discount on every visit.

### 5.3 Staff rights (fraud control)
Per-login rights: block cancelling bills or KOTs, reprinting, discounting, editing after print, changing taxes, seeing reports. A franchise owner can be limited to their own outlets. Settings changes such as auto-accept are logged.

### 5.4 Menu
Categories, variations, add-ons, combos, short codes, several menus with their own prices, dynamic pricing. **One on/off toggle** removes a sold-out item from counter, kiosk and delivery apps together. Chains make a change once and **push it to selected outlets**, with a tracking screen showing how far each push got.

### 5.5 Online orders
- Swiggy, Zomato, ONDC and others arrive in the POS; edit prices, images, items and availability for them from the dashboard.
- **Auto-accept** with a timer and auto-cancel.
- **Food-ready reminder** for orders waiting longer than a set time.
- Riders from Shadowfax, Pidge and Dunzo can be assigned `[OLD]`.

### 5.6 Payout reconciliation
You hand over Zomato and Swiggy payout reports; it lists **matched orders, status mismatches** (delivered vs cancelled), **amount differences** (tax, discount, rounding), **orders missing on either side**, and commission and discount per order.

### 5.7 Inventory
Central kitchen (request, supply, return damaged stock); raw materials with low-stock and expiry alerts; **multi-stage recipes** that deduct stock on each sale; purchase orders to suppliers or the central kitchen; bill payments; a supplier master; a daily closing tracker with a calendar of missed days; cost-of-goods chart; a catalogue of 50 lakh+ raw materials `[CLAIM]`.

### 5.8 Purchase Manager
Live price comparison across Hyperpure, DMart and your own vendors (upload their rate card), a "best match" cart, one-tap reorder; purchases appear in inventory within about two hours.

### 5.9 Captain app
Android phones and tablets; syncs with the POS; **works offline**; AI upsell suggestions; settle by cash, UPI or contactless card under ₹5,000.

### 5.10 Kitchen and pickup screens
- Kitchen display: single tickets plus a combined item list, per station, mark ready or out of stock; Android or Windows.
- Token display: Android TV, voice alert, Swiggy and Zomato OTP check-in for riders, works offline.

### 5.11 Guest self-service
- **Scan and order:** table QR, menu opens with no app, an OTP confirms, the KOT reaches the kitchen.
- **Kiosk:** floor or wall; UPI, card or counter (a pay-at-counter order reaches the kitchen only after payment); upsell prompts. Claims 2x faster checkout and 28% higher order value `[CLAIM]`.
- **Calling device:** four buttons (water, waiter, bill, cancel), over Wi-Fi to POS, captain app or TV; 15 to 20 days per charge; 20 m range.
- **Website:** built by Petpooja in under 30 minutes, orders into the POS, own payment gateway (Razorpay), no aggregator commission.

### 5.12 Reservations
Zomato Dining, District, EazyDiner, own link, phone and walk-ins in one list; assigns tables; frees them when the bill settles; saves the guest to the CRM.

### 5.13 Customers, loyalty, marketing
- **CRM:** one record per customer from counter, online, website and captain app; labels, notes, history, blacklist. Campaigns: add channel, make segment, send.
- **Loyalty wallet:** points and cashback, timed campaigns, top-up by cash, card or UPI, expiry, **OTP to redeem**, SMS on credit.
- **Marketing Manager:** WhatsApp templates and welcome, birthday and return journeys; ads on Meta, Snapchat and OTT; influencer partnerships; e-bill links to feedback and points; referrals; segmentation; Google, Zomato and Swiggy reviews in one place with AI-drafted replies; one dashboard for ad return, new vs returning, read rates, ratings, points, referrals.
- **Feedback:** tablet app, SMS link or QR on the bill; custom questions; collects birthdays; bad feedback alerts the biller.
- **SMS:** own sender ID, message packs.

### 5.14 Day end
Count cash by denomination, match card and UPI totals to the terminal batch and UPI account, log expenses, explain gaps, lock the day. Summary in under 5 minutes `[CLAIM]`. The Android app can close a day by hand for outlets open past midnight.

### 5.15 Reports
**94 named reports in eight groups** (orders, items, categories, customers, discounts and more), live "Dynamic Reports" dashboards (not on Local), head-office views by city and zone.

### 5.16 AI features (six, live today) `[SEEN]`
| Tool | What it does |
|---|---|
| Ask Me Anything | Plain-language questions about your own sales, in the dashboard |
| AI Inventory Agent | Keeps stock levels updated |
| Captain upsell | Suggests items at the table |
| AI Restaurant Report | Day-wise report |
| Purchase Manager | Price comparison and reorder |
| Petpooja Purchase | Turns vendor invoices into data |

Counts they publish: 200+ features in nine modules; 120+ marketplace services; integrations stated as 70+, 150+ and 200+ on different pages; 4 desktop and 11 mobile apps.

---

## 6. Partner API
`[3RD-PARTY mirror of the official spec, version 2.1.0. Official page: onlineorderingapisv210.docs.apiary.io]`

| Call | Purpose |
|---|---|
| `POST /mapped_restaurant_menus` | Full menu: order types, categories, items, variations, add-on groups, attributes, taxes, discounts, stock flag, combos |
| `POST /save_order` | Push an order into the POS |
| Partner `callback_url` | Petpooja sends status: accepted, rejected, food ready |
| Partner push-menu endpoint | Receives the full menu when it changes |
| Item stock and store on/off | Exist; exact paths not fully published `[UNKNOWN]` |

- Two AWS API Gateway addresses in Singapore, one for menu, one for orders.
- App key, app secret, access token and restaurant ID, issued **by emailing support**.
- Menu calls carry keys in headers; the order call carries them in the body.
- Order fields: restaurant, customer (name, phone, address, location), order (type, table, persons, charges, taxes, discounts, payment type, prep time, `otp`, `urgent_order`, `collect_cash`, `ondc_bap`), items with variation, add-ons and `gst_liability` (who pays the GST `[INFERRED]`).
- Third-party code on GitHub also uses sales and purchase export calls on `api.petpooja.com`; not in the published spec `[3RD-PARTY, unverified]`.

---

## 7. The add-on marketplace as a business map
The login page ships **173 add-on entries** to every visitor before sign-in `[SEEN]`:

- **Ordering and delivery:** Zomato, Swiggy, Uber Eats, Talabat, Careem, Keeta, Noon Food, GrabFood, foodpanda, ONDC, magicpin, Dineout, DotPe, Shadowfax, Pidge.
- **Loyalty and marketing:** own loyalty, **Reelo**, eWards, Bingage, One Loyalty, uEngage, vouchers, WhatsApp, SMS, feedback.
- **Payments:** Paytm, HDFC swipe, virtual wallet, Petpooja Pay (Razorpay, Axis, Bijlipay), Qlub.
- **Lending:** Petpooja Loan, Tata Capital, Flexi Loans, LoanTap, InCred, Niyogin, GetVantage, Open Capital, Finbii.
- **Hardware:** Posbank, Posiflex, iMin, Lenovo, Essae and other weighing scales, Bluetooth printer, digital display, kiosk.
- **Accounting and compliance:** Tally, Busy, Zoho, e-invoice.
- **Own plans and services:** POS Growth and Scale, Ultimate, training, Hyperpure purchasing with Zomato.

Full list in the Appendix.

---

## 8. Tech stack

| Layer | Finding |
|---|---|
| Marketing site | nginx behind CloudFront; images through Gumlet |
| Blog | Static files on S3 and CloudFront |
| Owner dashboard | Server-rendered PHP with **CakePHP** form tokens `[INFERRED]`, jQuery 3.7.1, Bootstrap 5, Swiper, CryptoJS |
| Services | Job posts ask for PHP (CodeIgniter, Laravel), Node.js and TypeScript with Express, MySQL, MongoDB, AWS `[3RD-PARTY]` |
| Desktop POS | Electron |
| Local build | Own database behind a Bridge Server on Windows |
| APIs | AWS API Gateway, Singapore `[3RD-PARTY]` |
| Cloud | AWS (India) listed as sub-processor; Google Cloud also in controls |
| Dashboard payments | Razorpay, Cashfree, PhonePe, Paytm `[security header]` |
| WhatsApp | AiSensy allowed in the dashboard `[INFERRED provider]` |
| Analytics and support | PostHog, CleverTap, Contentsquare, Hotjar, Google Analytics, Meta, Zoho SalesIQ, Looker Studio, Google Maps |

---

## 9. Security, data and compliance

- **Certifications:** SOC 1, SOC 2, ISO 27001:2022 `[SEEN, trust portal]`.
- **Sub-processors:** AWS (India), Google, Cloudflare, Atlassian, HubSpot, Sectigo.
- **Bug reporting:** program with safe harbour, `security@petpooja.com`; public disclosure needs written permission.
- **Data rights, important for owners:** the website terms grant Petpooja a "perpetual, irrevocable, nonexclusive, royalty-free" right to use "Your Content" "for any purpose including API partnerships with third parties", and define that content to include **customer information** and table data. Whether a signed restaurant agreement overrides this is `[UNKNOWN]`. Ask before relying on either reading.
- **Observations, nothing tested:** the production security header still lists a staging file server and a sandbox payment address (minor). The Android POS data-safety form says no user data is collected, although bills sync to the cloud `[my reading: the form looks inaccurate]`.

---

## 10. How they get customers
- Demos and field sales; "200+ cities" on the ground `[CLAIM]`.
- About 1,600 blog pages: 912 posts, 430 glossary entries, 143 templates, 76 free calculators.
- Reseller program (15%), webinars, free months of add-ons `[OLD]`.
- Setup done for you: menu and aggregator migration.

## 11. Weak spots
- Recent app reviews: lag, unexpected data on screen, extra charges for changes, calls not answered (average still 4.8).
- Hidden rupee pricing; no free trial.
- Features split across four builds, so buyers can pick one that lacks what they need later.
- Numbers that disagree between pages.
- Partner access needs manual approval.

## 12. Easy and hard to copy
**Easy:** basic billing screen, menu editor, table view, day-end summary, owner dashboard, coupon rules, staff rights.
**Medium:** KOT printing and kitchen screens, recipe-based inventory, multi-outlet menu push, GST invoicing, payout reconciliation.
**Hard:** offline billing with safe sync, delivery-app integrations (they need the apps' approval), 120+ partner connections, hardware across devices, field sales and support.

**Verdict: do not build a POS.**

---

## 13. Is it useful for us?

1. **Resell it.** 15% on each restaurant, no product to build.
2. **Reelo overlap, corrected.** Petpooja's own Marketing Manager already does WhatsApp campaigns, loyalty, referrals, segments and review replies. Pitching Reelo to a Petpooja restaurant means competing with Petpooja's upsell. Sell the **service of running campaigns** and use whichever tool the client has.
3. **Payout reconciliation** is a clear, painful problem. A simple spreadsheet-in, mismatch-list-out service could be offered to restaurants on any POS `[INFERRED: demand not tested]`.
4. **Insights bot, corrected.** Petpooja already has "Ask Me Anything". What is left is pushing a short daily message to owners who never open a dashboard.
5. **Copy the growth method:** free calculators, templates and a glossary for any niche ATOMZ targets.

---

## 14. Still not known
- Rupee prices today, renewal commission.
- Database design, sync and conflict rules, app internals (apps not opened).
- Dashboard screens first hand (login needed). The webinar describes them, but it is old.
- Current official API spec and the stock and store calls.
- Revenue, churn, paying outlet count.

To go further without breaking their terms: book a Petpooja demo or buy one outlet licence and record the screens.

## 15. Sources
- https://www.petpooja.com product pages (billing, inventory, menu, reports, CRM, offline POS, online orders, reconciliation, marketing manager, captain, kitchen display, scan and order, kiosk, calling device, token, reservations, loyalty, feedback, SMS, website, pricing, marketplace, reseller, about, security, terms, privacy, SLA)
- https://blog.petpooja.com/industry-business-guides/petpooja-pos-types-lite-android-local-electron-comparison/
- https://blog.petpooja.com/industry-business-guides/petpooja-pos-local-hardware-setup-guide/
- https://blog.petpooja.com/industry-business-guides/bridge-server-works-inside-pos-local/
- https://blog.petpooja.com/operations-workflows/must-try-features-petpooja-pos/
- https://blog.petpooja.com/finance-compliance/restaurant-day-end-report-how-close-and-reconcile/
- https://www.youtube.com/watch?v=8j5wgMbkiWs (webinar)
- https://billing.petpooja.com (login page only), https://trust.petpooja.com
- Google Play: `com.petpooja.pos`, `com.petpooja.billing`
- https://apis.io/providers/petpooja/ (third-party API mirror)
- https://yourstory.com/2025/09/dharana-capital-rs-137-crore-funding-round-restaurant-management-startup-petpooja

---

## Appendix: add-on entries in the public login page

Internal short names, as shipped, with repeats merged. 173 entries, 163 distinct names. A count in brackets means the name appears more than once. Many partner names are not explained anywhere public, so no purpose is guessed for them.

sms, captain order, feedback, ebill (9), white label, tally, sms feedback, hdfc swipe, zomato, swiggy, virtual wallet, homedelivery sms service, kiosk (2), own website, kds, token, weighingscale, qr print, paytm, bingage loyalty, reelo loyalty, currency conversion, ubereats, call center, ewards, device management, amazon s3 integration, smart inventory, restaurant loyalty, menu qr, dineout, flipkart, magicpin, online reconciliation, amazon, item purchase, shadowfax, uengage, invoice bazaar, petpooja plus, device calling (2), e invoice, whatsapp, feedback qr, petpooja pro, petpooja insights, green receipt, dotpe, airmenu, zoho, growth falcon, uengage flash, uengage prism, qlub pay, xirify, socon, blendfood, butomy, moozy, yumzy, grobux, zinggr, ondc, daidish, busy accounting, flashpe, oroboro, hellowcart, potafo, ckka, bizlyfy, refr, serving drives, zaaroz, speedyy, show activated outlets, myfojo, tipplr, eksecond, uengage ondc, talabat, qugometa, muncho, careem, velocity, open capital, ybites, grab food, petpooja loan, petpooja payroll, finbii, getvantage, whatsapp promotional, zyapaar, bigbyts, bookyapp, tasks by petpooja, invoice by petpooja, noonfoods, tata capital, flexi loans, petpooja growth, petpooja scale, glokal, incred, foodride, mealpe, foodjam, stream, niyogin, one loyalty, pidge, mysoftindiapms, foodpanda, paytm ondc, petpooja pay razorpay, petpooja pay axis, petpooja pay bijlipay, petpooja bilfree, pos growth, pos scale, pos growth renew, pos scale renew, voucher, petpooja zomato hyperpure, mrdivert, my website, loantap, bluetooth printer, pos ultimate plan, ultimate plan, rozgaar, other, ownly, digital display, essae, posbank, posiflex, imin, lenovo, intellend, petpooja studio, trozo, ppgom onetime, ppgom rental, pppaym onetime, pppaym rental, batao discount, mrp shop, loopbydistrict, ira, local growth, local scale, training, keeta, swishgo, mm core, mm growth, mm scale, pos mm core, pos mm growth, pos mm scale, toing
