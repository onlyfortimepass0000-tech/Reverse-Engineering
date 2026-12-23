# Reverse engineering REELO: findings

Date: 23 Dec 2026. Target: reelo.io, the loyalty and marketing platform for restaurants.

**Method.** Public material only: reelo.io pages, sitemap and robots.txt, the public "Reelo POS Integration" API collection on Postman, the app's public login page and the JavaScript it loads (about 650 files), and response headers. No account, no login, no call to Reelo's API, no source maps fetched. Personal data found along the way is **not** copied here.

**Tags.** `[SEEN]` read directly from a page or file. `[INFERRED]` my reading of the evidence. `[CLAIM]` Reelo's own marketing number, not checked. `[UNKNOWN]` could not be established.

---

## 0. One-paragraph summary

Reelo sells Indian restaurants a **retention machine**: it takes every bill from the billing software (POS), builds a customer profile from the mobile number, scores it, and then messages the customer on WhatsApp, SMS or email to bring them back with points, cashback, memberships, referrals and offers. It charges **per outlet per month, billed yearly**, with a free tier. The app is a React web app on AWS, the mobile app looks like a wrapper around it, and the whole POS integration is **10 publicly documented API calls**. It also runs a **partner program** that an agency can join.

---

## 1. The company

| | |
|---|---|
| Legal name | Reelo Technologies Private Limited `[SEEN]` |
| Founded | Nov 2017 by brothers Parin and Prit Sanghvi `[SEEN, About page]`. The site's metadata says 2021-11, which conflicts |
| Base | Ahmedabad (terms put disputes in Ahmedabad courts) `[SEEN]` |
| Funding | Headline: ₹8.3 cr from angel investor Gokul Rajaram `[SEEN, press page]` |
| Scale | "32,000+ restaurants" `[CLAIM, home page]`; the older API docs say "4,000 brands across 40 cities" |
| Target | Restaurants, cafés, QSR, bars, bakeries, desserts, pizzerias. API docs also name salons, spas, grocery, apparel and jewellery `[SEEN]` |
| Competitors it names | EasyRewardz, AiSensy, uEngage, EatApp, eWards, Fudr, Petpooja Loyalty (from robots.txt) `[SEEN]` |

---

## 2. Pricing

| Plan | Price | What you get |
|---|---|---|
| Forever Free | ₹0 | SMS and email campaigns, customer and business insights, customer import. **No** WhatsApp, loyalty, automations, feedback or QR |
| Growth | **₹3,250 per outlet per month**, billed yearly (₹39,000 + GST) | Loyalty, feedback, online reviews, automated and WhatsApp campaigns, smart QR, referrals |
| Scale | **₹6,500 per outlet per month**, billed yearly | Growth plus membership and a dedicated growth partner |
| Membership add-on | ₹2,000 per store per month, billed yearly, **+ 2.5% payment gateway** fee per membership sold | Prepaid memberships |

Other facts `[SEEN]`
- 14-day trial of Growth, then the free plan.
- **No refunds.** Cancel and you keep access to the end of the paid period.
- Payment by cards, netbanking, UPI and wallets.
- The pricing page contradicts itself: the Growth card says ₹3,250, the comparison table says ₹3,500.
- Messages are paid from a **credits** balance with auto top-up `[SEEN in app]`. The price per message is not published `[UNKNOWN]`.

---

## 3. Feature map

| Area | What it does `[SEEN unless marked]` |
|---|---|
| Customer CRM | 360° profile per mobile number (visits, spend, favourite items, timing), tags, CSV import and export, block/unblock |
| Segmentation | RFM (recency, frequency, monetary) segments, see 4.4 |
| Loyalty | Points, visit-based, cashback or tiered; branded page; expiry and reminders; bonus points for birthday, anniversary and email |
| Membership | Prepaid wallet or bundle, VIP tiers, sold online or in store, with KYC and bank account for payouts |
| Campaigns | One-off campaigns and automated journeys (first visit, lapsed, birthday, anniversary), templates, delivery reports |
| AI copilot | Chat that plans, drafts and schedules a campaign |
| WhatsApp | Branded sender name, shared inbox, chatbot |
| Feedback and reviews | Ask after billing, instant alert on bad ratings, push to Google, Zomato, TripAdvisor |
| QR codes | Printable codes with rewards, to capture data from walk-ins and third-party orders |
| Referrals | Share links with separate rewards for referrer and friend |
| Meta ads | Upload hashed customer segments as audiences, 0% markup on ad spend, Instagram DM and comment automation `[CLAIM]` |
| Digital bill | E-bill short links |
| Owner extras | Daily round-up "stories", monthly business review report with a share link, yearly "Wrapped", team roles and permissions, multi-outlet groups, cashier screen, in-store feedback app |

---

## 4. How it works, piece by piece

### 4.1 The core loop
```
Bill in the billing software (POS)
   -> sent to Reelo with the customer's mobile number
   -> profile updated, points or cashback added
   -> segment recalculated
   -> automated message (thank you / come back / birthday)
   -> customer returns, shows number, gets an OTP
   -> reward redeemed at the counter, bill sent again
```

### 4.2 The POS integration: 10 API calls
From the public Postman collection. Path prefix: `/v1/pos/integrations/{vendor_id}`.

| Call | Method and path | Purpose |
|---|---|---|
| Look up customer | `POST /rewards/customer` | Points balance, redeemable rewards, membership |
| Send OTP | `POST /points/authenticate` | OTP before redeeming (or earning, if the outlet requires it) |
| Redeem reward | `POST /redeem/coupon` | Verify OTP, redeem a tier reward |
| Redeem points | `POST /redeem/points` | Verify OTP, redeem cashback or points |
| Capture bill | `POST /bill/customer` | Customer and full bill: items, taxes, charges, split payments, order type and source |
| Push menu | `POST /menu` | Item and category list |
| Edit bill | `PATCH /update-bill` | Recalculate points |
| Delete bill | `POST /revert-points` | Take points back |
| Payment types | `PATCH /payment-types` | List of payment modes |
| Sale return | `POST /sale-return` | Refunds |

What the look-up returns: `loyalty_points`, `allow_redemption_today`, `min_bill_for_redemption`, `total_redeemable_points`, `cashback_redemption {percentage, fixed, active}`, `redemption_cap_on_max_bill_percentage`, and `membership {type: wallet | bundle, wallet_credits, ...}`.

How an outlet is identified: a `merchant_id` issued by Reelo and a `customer_key` (the branch key from the POS), both sent in the request body. The docs show only a content-type header on most calls. Whether the server checks anything more is `[UNKNOWN]` (not tested).

### 4.3 Loyalty rules (the guard rails)
- Minimum bill to redeem, and a **cap on redemption as a % of the bill**.
- Daily redemption limit (`allow_redemption_today`).
- **OTP on every redemption**, optionally on earning too.
- Exclude specific items or payment types from earning.
- Different cashback percentage per outlet.
- **Multiple-bill fraud alerts** (several bills on one number).
- Edited, deleted or returned bills reverse the points.

### 4.4 Customer segments `[SEEN in app code]`
The key idea is an **expected-return window**: how soon a customer should come back.

| Segment | Definition in the app |
|---|---|
| New | Visited once, still inside the window |
| Promising | 2+ visits, returning inside the window |
| Loyal | Frequent, recent returners |
| At Risk | Past the window, not yet lost |
| One-time Visitor | Visited once, did not return |
| Lost | Not visited in a long time |

Extra segments: VIP, Need Attention, Potential Loyalist, Cannot Lose, About to Sleep. How the window is calculated is server side `[UNKNOWN]`.

### 4.5 Campaigns and messaging
- Wizard steps: audience, channels, WhatsApp/SMS/email content, theme, reward, terms, redeemable outlets, time, review.
- WhatsApp goes through **Gupshup** (template IDs and error codes are Gupshup's). SMS uses a registered custom header under TRAI rules.
- Each channel has a credits ledger, message logs, delivery report, follow-ups and a daily send limit.

### 4.6 AI copilot
Endpoints: `campaigns/{store}/copilot/` with `session`, `validate`, `schedule`, `discard`, `reset` and `session/{id}/attention-done`. It starts from a recommended card or typed text. A separate endpoint, `utility/amazon-bedrock/llm-model`, shows **AWS Bedrock** is used for AI text. Which model is `[UNKNOWN]`.

### 4.7 Feedback to reviews
Feedback request within 5 to 10 minutes of the bill, on WhatsApp, SMS, email or an in-store tablet. A bad rating alerts staff with the table number, and can send an apology or reward. A good rating is prompted to post on Google.

**Do not copy that last step as described.** Google's review policy bans asking only happy customers for reviews ("review gating"). In our version, ask everyone.

---

## 5. Tech stack

| Layer | Finding |
|---|---|
| Marketing site | WordPress on WordPress.com hosting (headers), All in One SEO, Google Tag Manager `[SEEN]` |
| Web app | React single-page app, Redux, Vite build, installable PWA `[SEEN]` |
| App hosting | Amazon S3 behind CloudFront `[SEEN, headers]` |
| Mobile app | Code checks for `ReactNativeWebView`, so the app is very likely the website inside a React Native shell `[INFERRED]` |
| API | `api.reelo.io`; the documented bill-capture call points at a raw AWS API Gateway address in us-east-1 |
| Files | S3 in Mumbai (`ap-south-1`) |
| AI | AWS Bedrock |
| WhatsApp | Gupshup |
| Live chat updates | Pusher |
| Reelo's own billing | Razorpay and Zoho |
| Analytics and errors | PostHog and Amplitude (sent through Reelo's own domain), RudderStack, Sentry |
| Charts | Highcharts |

---

## 6. Backend and screen map

About **460 distinct API paths in 34 groups** are referenced by the app.

| Group | Paths | Covers |
|---|---|---|
| insights | 91 | Dashboards, customers, lifecycle, activity, reports |
| campaigns | 46 | Creation, audiences, automations, copilot |
| membership | 30 | Plans, pricing, promotions, QR |
| groups | 23 | Multi-outlet views |
| qr-code | 23 | Templates, scans, performance |
| cashier | 20 | Counter screen: look up, reward, redeem |
| feedback, utility | 19 each | Surveys; uploads, short links, moderation, AI |
| channel-header | 18 | WhatsApp sender names and templates |
| loyalty | 14 | Programme settings and guard rails |
| stores, auth, referral, channels | 12 to 13 each | |
| foodics, pos | 11, 9 | **Foodics** is a Saudi/Gulf POS, so there is a Gulf push |
| payments, subscriptions | 11 each | Credits, auto-pay, invoices, plans |
| whatsapp-chat, whatsapp-chatbot | 8, 7 | Inbox and bot |
| the rest | under 11 each | Team invites, bank details, onboarding, segments, daily round-up, reports |

Sign-up is a 5-step onboarding. Login supports email or mobile with OTP.

---

## 7. How they get customers

- **Free tier plus 14-day trial**, with sales demos for the paid plans.
- **Content and SEO:** about 720 public URLs: 267 blog posts, 245 glossary pages, 39 marketplace pages, 33 webinars, 24 case studies, plus idea galleries and free downloads. Competitor comparison pages exist but are hidden from search engines in robots.txt.
- **POS marketplace:** 36 listed partners (31 POS systems, 5 agencies), regions India and UAE & GCC. POS count is stated as 20+, 35+ and 50+ on different pages.
- **Partner program** `[SEEN]`
  - *Referral partner:* recurring commission on every subscription, paid monthly.
  - *Solutions partner:* commission **plus your own service fees (100% yours)**, marketplace listing, deal registration that locks the lead to you, training and certification.
  - Commission percentage is not published `[UNKNOWN]`.
- **Case studies** `[CLAIM]`: ₹1 crore+ loyalty revenue (The Pizza Bakery), ₹10 lakh in six months (Sattvam), ₹19 lakh+ from WhatsApp (Zoi).

---

## 8. Security and privacy observations

Nothing was tested or probed. These are visible in public files.

1. **Customer emails are hardcoded in a public app file:** 59 entries (58 unique account email addresses), each with a number the app uses as the WhatsApp daily send limit for accounts not on Gupshup. Anyone who opens the login page's code can read them. This is worth reporting to Reelo (contact@reelo.io). The addresses are not copied here.
2. **The POS API design** identifies outlets by IDs inside the request body, per the public docs. In our own build, sign every request with a secret key.
3. **A development server address** and a raw AWS gateway address appear in the public API docs. Minor, but avoid it.

---

## 9. Easy and hard to copy

**Easy (weeks):** customer database keyed on mobile, points and cashback ledger, redemption rules, segments, scheduled messages, QR sign-up, feedback form, referral links, dashboard.
**Medium:** WhatsApp through an approved provider with templates and opt-in, SMS registration under TRAI, memberships with payments, AI copilot, multi-outlet roles.
**Hard:** the **POS integrations** (this is the moat: without the bill, the loop does not start), trust with restaurant owners, onboarding and support at thousands of outlets.

---

## 10. Is it interlinkable and useful for us?

**Yes, this is the most directly usable of the targets so far.** Two routes:

1. **Become a Reelo partner (start here).** Sell managed retention to restaurants and cafés around Thane: set up loyalty, run the WhatsApp campaigns, charge a monthly fee on top of Reelo. No product to build. First confirm the commission rate and partner terms with Reelo.
2. **Build a light version for businesses Reelo is not focused on** (gyms, salons, clinics, coaching classes). The ATOMZ Enquiry Engine and Payment Reminders already have the skeleton: a customer list, a scheduler, sending and a dashboard. Add a points ledger, the expected-return window, WhatsApp through a provider, and a feedback-to-review flow. Start with CSV or manual bill entry instead of POS integrations.

**Links to earlier work:** lead scraping to list local restaurants, Remotion for campaign creatives, and the ListKit research for outreach to business owners.

**Worth copying:** the expected-return window, OTP on redemption, the redemption cap, the multiple-bill alert, and pricing per outlet billed yearly.

**Check before building:** WhatsApp opt-in rules, TRAI registration for SMS, and India's data protection law (DPDP).

---

## 11. Not verified or unknown
- Back-end language and database. `[UNKNOWN]`
- Price per WhatsApp, SMS or email message; partner commission rate. `[UNKNOWN]`
- How the expected-return window and segments are computed. `[UNKNOWN]`
- Which AI model is used on Bedrock. `[UNKNOWN]`
- Real customer numbers, revenue and churn. All marketing figures are `[CLAIM]`.
- Anything behind login. The help centre linked in older material returned "not found".

## 12. Sources
- https://reelo.io (home, pricing, feature pages, about, press, marketplace, partner program, privacy, terms, robots.txt, sitemaps)
- https://documenter.getpostman.com/view/14784368/TzzBov5g (POS Integration API)
- https://app.reelo.io/login and the JavaScript it loads
