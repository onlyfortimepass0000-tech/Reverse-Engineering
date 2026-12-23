# Reverse engineering PETPOOJA: findings

Date: 23 Dec 2026. Target: Petpooja, the restaurant billing (POS) platform.

**Method.** Public material only: petpooja.com and blog sitemaps, the public login page of `billing.petpooja.com` with its scripts and response headers, Google Play listings, the public trust portal, job posts, press reports, and a third-party mirror of the partner API spec (the official docs page was down all session). No account, no login, no call to any Petpooja API.

**Not done on purpose.** The Android and desktop apps were **not decompiled**. Petpooja's terms forbid reverse engineering the app.

**Tags.** `[SEEN]` read directly. `[INFERRED]` my reading of the evidence. `[CLAIM]` Petpooja's own number, not checked. `[3RD-PARTY]` press or a mirror, not Petpooja. `[UNKNOWN]` could not be established.

---

## 0. One-paragraph summary

Petpooja is the billing counter of Indian restaurants. A cloud POS with an offline mode sits at the centre; every order, from the table, the counter or Swiggy and Zomato, goes through it. Around that core it sells a **marketplace of add-ons** (kitchen screen, waiter app, kiosk, loyalty, payments, loans, hardware) and is now spreading into payroll, tasks and GST invoicing as an "operating system for businesses". The moat is not the software screens. It is the **integrations, the offline billing, the hardware support and the ground sales and support force**.

---

## 1. The company

| | |
|---|---|
| Legal name | Prayosha Food Services Pvt. Ltd. `[SEEN]` |
| Base | Ahmedabad |
| Founders | Parthiv Patel (CEO), Apurv Patel (CSO) `[SEEN]` |
| History `[SEEN, About page]` | 2011 started as a B2B food-delivery idea; 2013 cloud POS; 2017 offline mode; 2020 UAE and South Africa; 2023 Payroll; 2024 Tasks; 2025 Invoice |
| Staff | "1000+" `[CLAIM]` |
| Funding | Series C of ₹137 crore led by Dharana Capital, Sept 2025; about ₹185 crore raised in total `[3RD-PARTY]` |
| Revenue | About ₹102 crore in FY25 `[3RD-PARTY, one aggregator, unverified]` |
| Scale | Petpooja's own pages say 52,000+, 75,000+, 1,00,000+, 1,20,000+ and 1,50,000+ outlets or businesses `[CLAIM, inconsistent]` |
| Countries | India, UAE, South Africa; site pages also for Singapore, Malaysia, Thailand, US, Canada |
| Goal stated | 10 lakh businesses by 2030 |

---

## 2. Money: how they earn

| Stream | Detail |
|---|---|
| Subscription per outlet | **Core $50, Growth $95, Scale $135** a month, billed yearly, as shown to a US visitor `[SEEN]`. India prices are not published ("contact us") |
| Add-ons | Sold on top of the plan, each with its own activation inside the product (section 5.6) |
| Payments | "Petpooja Pay" with Razorpay, Axis and Bijlipay, and a POS-on-Paytm-device product ("Petpooja GO") |
| Lending | Loan partners are listed as add-ons (section 5.6) `[INFERRED: referral income]` |
| Hardware | Printers, terminals, kiosks, calling devices, digital displays |
| Other software | Attendo (payroll), Stepwise (tasks), Petpooja Invoice |

**Reseller program** `[SEEN]`: register, refer a restaurant, earn **15%** on the sale, paid within 10 to 12 days of onboarding. Asks for Aadhaar, PAN, cancelled cheque, email, business details and a GST number. Existing Petpooja users get ₹500 per referral. Whether the 15% repeats on renewal is `[UNKNOWN]`.

Which feature sits in which plan could not be read from the pricing page `[UNKNOWN]`.

---

## 3. The product family

| Product | What it is `[SEEN]` |
|---|---|
| Petpooja POS (desktop) | Built with **Electron** (named in their security scope) |
| Petpooja POS (Android) | Redesigned app, updated 15 Dec 2026, 500+ downloads: billing, KOT, online orders, stock, printers |
| Merchant app | Owner's live sales view. 5 lakh+ downloads, 4.8 stars from 27,200 ratings |
| Captain app | Waiters take orders at the table, works with the POS |
| Kitchen display, Token display | Screens for kitchen and pickup |
| Self-service kiosk, Scan and order, Restaurant website | Customer orders themselves |
| Reservation manager | Bookings from Zomato Dining, District, EazyDiner, phone, walk-ins |
| Purchase manager | Buying and vendors; compares prices across platforms |
| Invoice and Invoice POS | GST billing for retail and B2B |
| Attendo (Admin, Employee, Face) | Payroll and attendance, formerly Petpooja Payroll |
| Stepwise | Tasks, formerly Petpooja Tasks |
| Others in the store | Petpooja Track (field force), Munshi |

---

## 4. Feature map of the POS

- **Billing:** 3-click bill, quick bill by name or short code, barcode, split and merge, part payments, dues, advance orders, discounts, coupons, taxes, packaging and delivery charges, digital bill, UPI QR on the bill, item names in local languages.
- **Orders:** dine-in, takeaway, delivery, table view, running orders, kitchen tickets split by category, item instructions.
- **Menu:** categories, variations, add-ons, combos, price and discount control, online menu and availability.
- **Inventory:** stock levels, automatic deduction on each sale, low-stock alerts, day-end stock report, purchases.
- **Multi-outlet:** central kitchen, one login for all branches, unlimited terminals and user rights.
- **Money control:** day-end closing, expenses, withdrawals, outstanding balances, aggregator payout reconciliation.
- **Customers:** built-in CRM, loyalty wallet, SMS and WhatsApp messages, feedback (tablet app, SMS link, QR on the bill).
- **Reports:** 80+ reports, custom dashboards.
- **Works on:** Windows, Android, iOS; Bluetooth, USB, Wi-Fi, LAN and dot-matrix printers `[SEEN, FAQ]`.

---

## 5. How it works, piece by piece

### 5.1 The billing loop
```
Order (table / counter / phone / Swiggy / Zomato / own website)
  -> kitchen ticket (printer or kitchen screen)
  -> bill (taxes, discounts, split)
  -> payment (cash, card, UPI)
  -> stock deducted by recipe, customer record updated
  -> day-end closing -> reports on the owner's phone
```

### 5.2 Offline first
Billing continues without internet for **up to 5 days** and syncs to the cloud afterwards `[SEEN, Android POS listing]`. This is the feature they date to 2017 and lead with. How the local store and conflict handling work is `[UNKNOWN]`.

### 5.3 Aggregator orders
Swiggy, Zomato and others arrive in the POS. Staff accept and set preparation time there; item and outlet availability is switched from the same place; a reconciliation add-on matches payouts against POS orders.

### 5.4 Partner API (the "online ordering" API)
`[3RD-PARTY mirror of the official spec, version 2.1.0. Official page: onlineorderingapisv210.docs.apiary.io]`

| Call | Purpose |
|---|---|
| `POST /mapped_restaurant_menus` | Fetch a restaurant's full menu: order types, categories, items, variations, add-on groups, attributes, taxes, discounts, stock flag, combos |
| `POST /save_order` | Push an order into the POS |
| Partner `callback_url` | Petpooja calls it with status: accepted, rejected, food ready |
| Partner push-menu endpoint | Petpooja sends the full menu when it changes |
| Item stock and store on/off | Exist, but exact paths are not fully published `[UNKNOWN]` |

- Two AWS API Gateway addresses in Singapore (`ap-southeast-1`), one for menu, one for orders.
- Access needs an app key, app secret and access token, plus a restaurant ID. You get them by **emailing support**: there is no self-serve signup.
- Menu calls send the keys as headers; the order call sends them **inside the request body**.
- Order fields worth noting: `gst_liability` per item (who pays the GST, restaurant or aggregator `[INFERRED]`), `ondc_bap` (ONDC network), `otp`, `urgent_order`, `collect_cash`, `table_no`, `no_of_persons`, `min_prep_time`.
- Third-party code on GitHub also uses sales and purchase export calls on `api.petpooja.com`. These are not in the published spec `[3RD-PARTY, unverified]`.

### 5.5 Login
Mobile number or email with a country code (+91 by default), or Google sign-in. Protected with CakePHP's form tokens `[INFERRED]`.

### 5.6 The add-on marketplace, the real business map
The login page ships a configuration list of **173 add-on entries** to every visitor, before sign-in `[SEEN]`. Each has a details screen and an activation action. It shows what Petpooja sells or connects to:

- **Ordering and delivery:** Zomato, Swiggy, Uber Eats, Talabat, Careem, Keeta, Noon Food, GrabFood, foodpanda, ONDC, magicpin, Dineout, DotPe, Shadowfax, Pidge.
- **Loyalty and marketing:** Petpooja's own loyalty, **Reelo**, eWards, Bingage, One Loyalty, uEngage, vouchers, WhatsApp, SMS, feedback.
- **Payments:** Paytm, HDFC swipe, virtual wallet, Petpooja Pay (Razorpay, Axis, Bijlipay), Qlub.
- **Lending:** Petpooja Loan, Tata Capital, Flexi Loans, LoanTap, InCred, Niyogin, GetVantage, Open Capital, Finbii.
- **Hardware:** Posbank, Posiflex, iMin, Lenovo, Essae weighing scale, weighing scale, Bluetooth printer, digital display, kiosk.
- **Accounting and compliance:** Tally, Busy, Zoho, e-invoice.
- **Own plans and services:** POS Growth, POS Scale, Ultimate, Core, Growth and Scale bundles, training, Hyperpure purchasing with Zomato.

Full list in the Appendix. Note that Petpooja sells **both its own loyalty and Reelo**.

---

## 6. Tech stack

| Layer | Finding |
|---|---|
| Marketing site | nginx behind CloudFront; images through Gumlet `[SEEN]` |
| Blog | Static files on S3 and CloudFront `[SEEN]` |
| Owner dashboard | Server-rendered PHP, **CakePHP** form tokens `[INFERRED]`, jQuery 3.7.1, Bootstrap 5, Swiper, CryptoJS; static files on `billingcdn.petpooja.com` |
| Services | Job posts ask for PHP (CodeIgniter, Laravel), Node.js and TypeScript with Express, MySQL, MongoDB, AWS `[3RD-PARTY]` |
| Desktop POS | Electron `[SEEN]` |
| APIs | AWS API Gateway, Singapore `[3RD-PARTY]` |
| Cloud | AWS (India) as a listed sub-processor; Google Cloud also appears in controls `[SEEN]` |
| Payments in the dashboard | Razorpay, Cashfree, PhonePe, Paytm `[SEEN, security header]` |
| WhatsApp | AiSensy is allowed in the dashboard `[INFERRED: WhatsApp provider]` |
| Analytics and support | PostHog, CleverTap, Contentsquare, Hotjar, Google Analytics, Meta, Zoho SalesIQ chat, Looker Studio dashboards, Google Maps `[SEEN, security header]` |

---

## 7. Security and compliance

- **Certifications:** SOC 1, SOC 2 and ISO 27001:2022 `[SEEN, trust portal]`.
- **Sub-processors:** AWS (India), Google, Cloudflare, Atlassian, HubSpot, Sectigo (US).
- **Bug reporting:** a vulnerability program with safe harbour for good-faith researchers; `security@petpooja.com`. It bans public disclosure without written permission.
- **Observations, nothing tested:**
  - The production security header still lists a staging file server and a sandbox payment address. Minor.
  - The Android POS data-safety form says **no user data is collected**, while its listing says bills sync to the cloud. Google counts data sent off the device as collected, so the form looks inaccurate `[my reading]`.

---

## 8. How they get customers

- **Field sales and demos:** every product page ends in "Book a Demo"; "200+ cities" ground presence `[CLAIM]`.
- **SEO at scale:** the blog sitemap has about 1,600 pages: 912 posts, 430 glossary entries, 143 templates, 76 free calculators (food cost, cloud kitchen profit, GST and more).
- **Reseller program:** 15% commission.
- **Partners:** POS migration done for you, aggregator setup moved over.
- **Support:** 24x7 phone support is a headline promise.

---

## 9. Weak spots

- **Support and reliability complaints** in recent app reviews: lag, unexpected data on screen, extra charges for changes, calls not answered. The average is still 4.8.
- **Opaque India pricing.**
- **Numbers that disagree** across their own pages.
- **Closed API:** partners need manual approval.

---

## 10. Easy and hard to copy

**Easy:** a basic billing screen, menu editor, table view, daily reports, owner's mobile dashboard.
**Medium:** kitchen tickets and printer support, inventory with recipes, multi-outlet, GST invoicing.
**Hard:** reliable offline billing with sync, Swiggy and Zomato integrations (they need the aggregators' approval), 200+ partner connections, hardware across many devices, on-ground sales and 24x7 support.

**Verdict: do not build a POS.** It is a support and integration business, not a software weekend project.

---

## 11. Is it interlinkable and useful for us?

1. **Resell it (quickest).** 15% on each restaurant you bring, no product to build. Pair it with the **Reelo partner program**: billing from Petpooja, repeat customers from Reelo, setup and campaigns from your agency. Reelo already connects to Petpooja.
   - Watch the conflict: Petpooja also sells its own loyalty add-on.
2. **Build beside it, not against it.** Owners get 80+ reports but few answers. A WhatsApp summary that says "what changed today and what to do" is a small product on top. It needs data access that Petpooja must grant, or a manual CSV upload to start.
3. **Copy the growth method.** Free calculators, templates and a glossary bring restaurant owners in. The same pattern fits ATOMZ for any local-business niche.
4. **Links to earlier work:** the Reelo teardown (partner route), ListKit research (reaching owners), Remotion (campaign videos).

---

## 12. Not verified or unknown
- India price list, plan-by-feature breakdown, renewal commission. `[UNKNOWN]`
- Database design, sync method, desktop app internals. `[UNKNOWN]` (apps not opened)
- Current official API spec; the mirror may be out of date.
- Revenue, churn, paying outlet count. `[UNKNOWN]`
- Anything behind login.

## 13. Sources
- https://www.petpooja.com (product, pricing, marketplace, reseller, about, security, terms) and https://blog.petpooja.com sitemaps
- https://billing.petpooja.com (login page only)
- https://trust.petpooja.com
- Google Play: `com.petpooja.pos`, `com.petpooja.billing`
- https://apis.io/providers/petpooja/ and https://github.com/api-evangelist/petpooja (third-party mirror)
- Funding: https://yourstory.com/2025/09/dharana-capital-rs-137-crore-funding-round-restaurant-management-startup-petpooja , https://entrackr.com/news/petpooja-raises-155-mn-series-c-at-over-3x-valuation-premium-10512396

---

## Appendix: add-on entries in the public login page

Internal short names, as shipped, with repeats merged. 173 entries, 163 distinct names. A count in brackets means the name appears more than once. Many partner names are not explained anywhere public, so no purpose is guessed for them.

sms, captain order, feedback, ebill (9), white label, tally, sms feedback, hdfc swipe, zomato, swiggy, virtual wallet, homedelivery sms service, kiosk (2), own website, kds, token, weighingscale, qr print, paytm, bingage loyalty, reelo loyalty, currency conversion, ubereats, call center, ewards, device management, amazon s3 integration, smart inventory, restaurant loyalty, menu qr, dineout, flipkart, magicpin, online reconciliation, amazon, item purchase, shadowfax, uengage, invoice bazaar, petpooja plus, device calling (2), e invoice, whatsapp, feedback qr, petpooja pro, petpooja insights, green receipt, dotpe, airmenu, zoho, growth falcon, uengage flash, uengage prism, qlub pay, xirify, socon, blendfood, butomy, moozy, yumzy, grobux, zinggr, ondc, daidish, busy accounting, flashpe, oroboro, hellowcart, potafo, ckka, bizlyfy, refr, serving drives, zaaroz, speedyy, show activated outlets, myfojo, tipplr, eksecond, uengage ondc, talabat, qugometa, muncho, careem, velocity, open capital, ybites, grab food, petpooja loan, petpooja payroll, finbii, getvantage, whatsapp promotional, zyapaar, bigbyts, bookyapp, tasks by petpooja, invoice by petpooja, noonfoods, tata capital, flexi loans, petpooja growth, petpooja scale, glokal, incred, foodride, mealpe, foodjam, stream, niyogin, one loyalty, pidge, mysoftindiapms, foodpanda, paytm ondc, petpooja pay razorpay, petpooja pay axis, petpooja pay bijlipay, petpooja bilfree, pos growth, pos scale, pos growth renew, pos scale renew, voucher, petpooja zomato hyperpure, mrdivert, my website, loantap, bluetooth printer, pos ultimate plan, ultimate plan, rozgaar, other, ownly, digital display, essae, posbank, posiflex, imin, lenovo, intellend, petpooja studio, trozo, ppgom onetime, ppgom rental, pppaym onetime, pppaym rental, batao discount, mrp shop, loopbydistrict, ira, local growth, local scale, training, keeta, swishgo, mm core, mm growth, mm scale, pos mm core, pos mm growth, pos mm scale, toing
