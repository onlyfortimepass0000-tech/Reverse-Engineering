# Reverse engineering RUZUKU: findings

Date: 19 Dec 2026.

**Method.** Public material only: ruzuku.com (marketing site, sitemap, robots, pricing, features, changelog, security, FAQ), the public login page of the app (`courses.ruzuku.com`), the front-end JavaScript that page loads (373 module files, about 5 MB), response headers, and the help-centre front page. No account, no login, no private or authenticated endpoint called. Everything in section 6 is read from shipped client code, not from calling the server.

**Tags.** `[SEEN]` read directly from a page or file. `[INFERRED]` my reading of what the evidence implies. `[CLAIM]` Ruzuku's own marketing claim, not independently checked. `[UNKNOWN]` could not be established.

---

## 0. One-paragraph summary

Ruzuku is a small, long-running (since 2011, founder-led) all-in-one platform for coaches and educators to build, sell and teach cohort-style online courses. Its pitch is "zero transaction fees, unlimited courses, community and live sessions built in, and humans or AI answering instantly". Two plans are sold (Core $99/mo, Pro $199/mo) plus a free tier capped at 5 students. Under the hood it is a **multi-tenant white-label course engine**: a Preact-style single-page app, a typed RPC API of about 536 calls in 70 groups, Stripe Connect and PayPal for money, BigBlueButton or Zoom for live sessions, HLS video with AI transcription, and a hidden, not-yet-sold email-automation and scheduling layer. It is a content-led SEO machine too: **987 public URLs, 750 of them guides.**

---

## 1. What it is

| | |
|---|---|
| Category | Online course platform for coaches, educators, nonprofits, therapists, yoga and spiritual teachers `[SEEN]` |
| Tagline | "The simple, fun way to create and sell online courses." Core promise: unlimited students, **0% transaction fees** `[SEEN]` |
| Founder / CEO | Abe Crystal, PhD (education research background) `[SEEN]` |
| Team | Small: named engineers, support experts, customer-success and billing staff on the About page `[SEEN]` |
| Scale claims | 32,000+ courses published, 1,000,000+ students, 30,000+ course creators, $80M+ creator revenue, 9.3M discussion posts `[CLAIM]` |
| Evidence claim | Courses with lesson-level discussions complete at 51% vs 37% without, from 1.3M enrollments (Aug 2026) `[CLAIM]` |
| Philosophy | Cohort learning: content plus activities plus discussion plus an expert "Guide"; not a marketing-funnel builder `[SEEN]` |
| Terminology | Instructor = **Guide**; co-teacher = **Facilitator**; the site can rename Course/Module/Lesson/Meeting to the owner's own words `[SEEN]` |
| Position vs rivals | Targets people leaving Teachable, Kajabi, Thinkific, Podia, LearnWorlds, Mighty Networks, Skool on price creep and thin support `[SEEN]` |

---

## 2. Pricing and plans (monthly USD, as published 19 Dec 2026)

| | Free | Core | Pro |
|---|---|---|---|
| Price | $0 | **$99/mo** ($997/yr, about $83/mo) | **$199/mo** ($1,997/yr, about $166/mo) |
| Students | 5 enrolled at a time | Unlimited | Unlimited |
| Courses | Unlimited | Unlimited | Unlimited |
| Transaction fee | 0% | 0% | 0% |
| Live meetings | Built-in (60 on camera with breakouts, or 250 presentation) + Zoom | same | same |
| Video | 1080p, 2 GB per file | 1080p, 2 GB | **4K, 4 GB**, AI transcripts, captions, transcript search |
| Selling | Sales pages, payment plans, subscriptions, coupons, bundles, gifts | + up to 3 checkout upsells, invitations (1,000 per list) | Unlimited upsells, **digital product sales** |
| Brand | Ruzuku-branded | Ruzuku-branded | **White-label, custom domain, branded login, storefront**, GA + Meta Pixel |
| Team | Single owner | Single owner | **Multiple instructors/admins, co-teacher courses, bulk enrollment**, certificates, custom form fields, label renaming |
| Support | Tech support for you and your students (AI instant answers + humans within one business day) | same | same |
| Guarantee | none | 30-day money-back | 30-day money-back |

Other facts `[SEEN]`:
- Cancelling moves the account to Free; courses and sales history stay; students keep access but count toward the Free plan's 5 places.
- **Nonprofit/edu:** 30% off annual (Core $698/yr, Pro $1,398/yr), purchase-order invoicing, or a one-time **$4,950 Lifetime Pro grant**.
- Payment processors charge their own fees: Stripe 2.9% + $0.30 per US card sale, PayPal Checkout 3.49% + $0.49.
- Ruzuku's own comparison (Nov 2026) `[CLAIM]`: Teachable Builder $89 (10 products, $0.50/mo per free student above 100), Kajabi Basic $179 (5 products, 2,500 contacts), Thinkific Start $109 (0.5% on some sales), Podia Shaker $99 (150 products), LearnWorlds Pro Trainer $99 (2,000 monthly active learners).
- Sales motion: a free 20-minute "Course Clarity Call" and a 45-minute nonprofit call with a named person; no sales team.

---

## 3. Feature map (what the product does)

Ruzuku's own checklist lists 63 capabilities (36 native, 16 partial, 3 via integration `[CLAIM]`). Grouped:

**Build**
- Visual course editor: modules, lessons, rich content; scheduled (cohort), drip and open/self-paced courses; copy a course to run a new cohort; done-for-you templates.
- Media: built-in video hosting and streaming, audio, inline PDFs, any downloadable file, global CDN; one "Add media" window (upload, record, recent, library, embed YouTube/Vimeo/Loom); media library with folders, tags and course filters; resumable uploads.
- Pro: AI transcription of every video/audio/meeting, auto captions, searchable transcripts, course-wide transcript search, 4K.

**Teach and engage**
- Discussions per lesson, threaded, with instructor badges; rich replies (images, PDFs, video); direct messages; student profiles; email announcements and notifications; weekly or daily digests; option to lock discussions when a course ends.
- Assessments: quizzes, polls, assignments with approve/reject/feedback, **video feedback**, reviewer notes, progress-gated lessons.
- Live: built-in video meetings (BigBlueButton, with whiteboard, polls, chat, breakouts, recording) or Zoom integration; calendar with iCal feeds; reminders in each student's time zone; meetings can be scheduled in any zone; recordings become lessons.
- Certificates of completion (Pro), custom registration form fields (Pro), course dashboard with completion and engagement.

**Sell**
- Sales pages per course; prices of three kinds: **free, payment plan, subscription**; multiple price points with different access; coupons; bundles; gifts; checkout upsells; storefront (Pro); Stripe (Connect) + PayPal; Stripe Link; automatic failed-payment retry; multi-currency.
- Tracking: Google Analytics, Meta Pixel (Pro).

**Run the business**
- Access controls: progress requirements, time limits, free-trial windows, price-based access.
- Student import, bulk invite/enroll, merge duplicate student accounts.
- White-label site: custom domain, branded login (centered or two-column layout), fonts and colours, rename the vocabulary.
- Zapier (triggers for enrollment, lesson and course completion, quizzes, assignments, comments, cancellations, with coupon and purchase data).
- Daily backups, "99.9% uptime", status page.

**What is deliberately not there** `[INFERRED from the nav and plans]`: no native email marketing for sale, no funnel/landing builder beyond sales pages, no affiliate system, no mobile app. (Hidden code for email automation and a scheduling product does exist: see 6.7 and 6.8.)

---

## 4. How the business is run

- **Pricing is the weapon.** Flat price, unlimited everything, 0% fees; the comparison table is the sales page.
- **Content-led SEO at scale.** The sitemap has 987 URLs `[SEEN]`: 750 under `/learn`, 112 niche pages under `/for/` (yoga teachers, therapists, healers and so on), 31 customer examples, 25 comparison pages (`/compare/...`), 13 free tools, 11 "who it's for", 8 use-case, 6 how-it-works. A page for each audience times each topic.
- **Free tools as lead magnets:** Platform Fit Quiz, Fee Calculator (0% vs 10% fees), Pricing Calculator, Revenue Calculator, Outline Generator.
- **Crawler-friendly on purpose:** robots.txt explicitly allows GPTBot, ChatGPT-User, OAI-SearchBot, ClaudeBot, Claude-SearchBot, Claude-User, Claude-Web, Anthropic-AI, PerplexityBot, Perplexity-User and meta-webindexer, and was updated Nov 2026. They are optimising to be cited by AI answers.
- **Proof as marketing:** customer stories, a reviews page (G2 and Capterra links), a "why creators leave" page built from 124 public reviews of competitors across 8 platforms.
- **Human-light support:** an AI help assistant answers any time; humans take what it can't, within one business day; students get their own support path. This is a headline benefit.
- **Distribution side-deals:** an AppSumo activation flow exists in the app (lifetime-deal redemptions).

---

## 5. Tech stack

### 5.1 Front end `[SEEN]` unless marked
| Layer | Finding |
|---|---|
| Marketing site | React-rendered (`charSet` attributes, Vite-style hashed `/assets/…` files), self-hosted fonts (DM Sans, Libre Baskerville), Google Tag Manager, a Help Scout beacon, Calendly links, Supademo demos `[INFERRED: React SSR or prerender]` |
| App | **Single-page app at `courses.ruzuku.com`**, code-split into **373 JS modules** loaded through an **import map** that remaps each module's content hash, so a release only invalidates changed modules |
| UI runtime | Preact-style JSX (props use `class`, not `className`) `[INFERRED]`; Tailwind utility classes; own component set |
| Build | Vite with **Rolldown** (a module named `rolldown-runtime`); source-map comments in every file |
| Router | Own lazy router; routes declare an `authLevel` (guide, student, admin, superadmin) |
| Rich text | An in-house editor ("minidoc") |
| Video player | **Vidstack** + **hls.js** (adaptive HLS) |
| Captions | SRT and SSA subtitle parsers in the client |
| Payments in browser | Stripe.js, Stripe Link, Stripe Connect onboarding, PayPal |
| Errors | Sentry |
| i18n | English and Spanish bundles (`en`, `es`) |
| Release safety | Entry-load failure handler retries a stale module reload at 0 s, 5 s, 15 s; the page config carries a build version (a git commit hash) and a maintenance date |

### 5.2 Back end and infrastructure
| Concern | Finding |
|---|---|
| App hosting | **Render** (header `x-render-origin-server: Render`) behind **Cloudflare** (`server: cloudflare`) |
| Static/video CDN | `cdn.ruzuku.com` for files, `video.ruzuku.com` for HLS video |
| Sandboxed embeds | `embed.ruzukuassets.com` is a separate "scriptable domain" for user-supplied raw HTML cards (keeps their scripts away from the app origin) |
| Email | **Mailgun**, with a per-tenant Mailgun sending domain |
| Live meetings | **BigBlueButton** ("Ruzuku Live"), upgraded to its latest stable release in April 2026 per the changelog; Zoom via OAuth as the alternative |
| Support | Help Scout beacon plus an in-house AI assistant and a support-admin back office |
| Status | Third-party uptime monitor (NodePing), redirected from `status.ruzuku.com` |
| Analytics | GA4, plus a Hyros tracking module (ad attribution) |
| AI | AI transcription (stated in marketing), an AI course-draft interview, an AI community-reply assistant, an AI help assistant (see 6.9). Models and vendors not stated `[UNKNOWN]` |
| Voice agent | The page config carries an interview agent id and a LiveKit WebSocket URL whose project name belongs to a sibling product called "coachmira" `[INFERRED: a real-time voice/video agent used for the AI interview]` |
| Data location | United States, encrypted in transit and at rest, daily backups, MFA for infrastructure access `[CLAIM]` |

---

## 6. The app, bit by bit (from its own client code)

### 6.1 The API is a typed RPC called `/rpx`
The client builds calls dynamically: `api.<group>.<method>(arg)` becomes `/rpx/<group>/<method>`.
- Methods whose name starts with `get` go out as **GET** with the argument as `?arg=<url-encoded JSON>`; everything else is a **POST** with a JSON body. A short allow-list of `get…` names is forced to POST because their arguments are large or sensitive (current user, integrations, sign-in links, meeting join URL, calendar settings).
- Every request sends a `csrf` header read from a `<meta name="csrf">` tag.
- Replies are JSON with a revival step (so date strings become Date objects).
- 70 groups, **about 536 distinct methods** (538 pattern matches) are called from the client. The full list is in the Appendix. It is not a documented public API; the official integration surface is Zapier.

Group sizes (top): mail 62, courses 35, ruzcal 28, assessments 22, admin 22, support 22, auth 20, supportAdmin 19, mediaManager 19, meetings 18, upsells 17, courseAccess 16, tenants 14.

### 6.2 Multi-tenancy and white-labelling
- Each teacher's site is a **tenant** record: name, domain, notification email, locale, a **terminology map** (course, module, lesson, meeting, discussion, notification, person, guide, facilitator, each singular, plural and capitalised), style tokens (button radius 6, container radius 24, padding 48, shadow softness and opacity, gradient on/off, login layout), and plan flags (`isCore`, `isDemo`).
- Terminology is applied app-wide, which is how a site can say "workshops" instead of "lessons".
- Custom domains: `domains.addAccountDomain/removeAccountDomain/setDefaultAccountDomain`, `tenants.checkDomain/validateDomain/getDomainStatus/updateTenantDomains`, `tenants.updateTenantMailgunDomain` (so email also sends from the teacher's own domain).
- Per-course CSS is fetched from `/api/course_css/<courseId>.css`.
- Roles seen in routes: **superadmin** (Ruzuku staff), **admin** (site owner/admins), **guide** (instructor), **student**. Plan levels: free, core, pro.
- Staff tooling: `admin.mimicUser/unmimicUser` (act as a user for support), `mergeStudentAccounts`, audit logs per course and per user, "recent errors" per user.

### 6.3 Sign-in
Passwordless first: email **sign-in link**, one-time **code** (OTP), **one-click** magic links embedded in emails, plus normal passwords (forgot, choose, secure-account steps) and rate-limit pages (`too-many-attempts`). New accounts can be created inside a purchase or invitation flow.

### 6.4 Courses, modules, lessons
- Group `courses` (create, copy, publish/unpublish, archive, rename, style, sales page, access format), `modules` (create, reorder), `lessons` (create, copy, save, progress), `courseSettings` (membership limits, notifications), `profileFields` (custom registration questions), `checklist` (setup steps).
- Course "access format" decides scheduled vs drip vs open; "scheduled items" feed the calendar.
- A course has a **Guide view** (`guide-course-overview, -modules, -students, -discussions, -assessments, -meetings, -messages, -calendar, -certificate, -salespage, -style, -settings, -invitations, -profile-fields`) and a **Student view** (`student-course-overview, -modules, -discussions, -meetings, -members, -calendar, -preferences, -salespage`).
- Onboarding creates a course from an **AI-assisted draft** (see 6.9).

### 6.5 Money: prices, checkout, subscriptions
- A **price** attaches to a course or product and is one of three kinds in the UI: `free`, `paymentplan`, `subscription` (plus one-time). Multiple prices per course give different access levels.
- Checkout is two calls: `courseCheckout.provision` (create the pending account/enrolment) then `courseCheckout.purchase` (charge), with `getCourseCheckoutState`, `getProvisioningState`, `noteClosedCheckout`, `reportClientError`, and `syncStripePurchase` to reconcile after the fact.
- **Upsells** are first-class: offers attached to prices, with stats, ordering and archiving (`upsells.*`, 17 methods), including `purchaseUpsell` at checkout.
- **Gifts** (buy for someone, accept later), **coupons** (`payments.getCouponByCode`, `coupons.loadCoupons`), **bundles** (`guideBundles.*`), storefront (`storefront.*`).
- Subscription lifecycle: `subscriptionStatus.cancelPurchase/keepPurchase/getActiveSubscriptions/updateShouldDisableAccessWhenCanceled`.
- Teacher payouts: `stripeConnect.getStripeConnectUrl/disconnectStripe/getStripeSummary` (Stripe Connect), PayPal modules.
- **Ruzuku sells its own plans through the same engine.** The pricing table component (`pricingTable.getCorePricing`, `core-checkout`, `core-provision`, `myCorePayments`, `planScreen.changePlan/previewChange`) links to the same checkout URL by price id, and the main site is itself a tenant flagged `isCore`. `[INFERRED: dog-fooding]`
- `closedCheckoutNotices` and `trackUpsellBounces` handle "sales closed" and abandoned-upsell tracking.

### 6.6 Video, media and files
- **Resumable multipart upload:** the client slices a file into parts, `PUT`s each part to a pre-signed URL, reads the `ETag` from the response, retries each part up to 3 times, and can resume after a network drop. This is the standard S3-style multipart pattern.
- Files get a "managed file" record (`mediaManager.*`: folders, tags, moves, archive, duplicates, usage by course, `originals` and a file dashboard for staff).
- Playback is **HLS** with an adaptive ladder: 480p, 720p, 1080p, and a 2160p rung for Pro (per the changelog, June 2026).
- Captions and transcripts: `files.saveCaptions`, `setVideoPoster`, transcription flag on the tenant (`transcribeMediaFiles`), SRT/SSA parsers in the player.
- Meeting recordings are fetched and treated as lesson media (`meetings.getMeetingRecordings`, `recording-player`).

### 6.7 Live meetings and calendar
- Meetings belong to a course: create, duplicate, reschedule, move to draft, reminders with preview, join URL, slides file, recordings, plus **Zoom account connect and meeting auto-create** (`zoom.*`, `createMissingZoomMeeting`).
- Calendar: `guideCalendar.*` with a private **iCal feed URL** (`ensureFeedUrl`, `resetFeedUrl`), Google Calendar OAuth (`google.*`), and per-student time-zone handling.

### 6.8 "Ruzcal": a built-in scheduling product (Calendly-style) `[SEEN in code, not on the public site]`
28 methods in `ruzcal`, plus `ruzcalEventTypes`, `ruzcalEvents`, `ruzcalForms`:
hosts with URL prefixes, availability schedules and overrides, event types with categories and custom messages, public booking pages with forms, monthly bookings, external iCal import, Google integration, its own checkout (`calendarCheckout`), and its own pricing (`pricingTable.getCalendarPricing`). Guide-level routes (`cal-*`) exist for all of it. This is a **second product in the same codebase** (1-on-1 bookings and coaching sessions).

### 6.9 AI features inside the app
| Feature | Evidence |
|---|---|
| AI help assistant | Help is "answers capability"; `support.getHelp`, conversations, `supportAdmin.sendReply`, decision briefs and review queues for staff |
| AI course-draft interview | `aiInterview.saveInterview`, `guideOnboarding.draftSuggestions`, `createCourseFromDraft`, an interview agent id and a LiveKit URL in the page config |
| Instant courses | `instantCourses.*`, `admin-instant-courses` (staff-gated) and "buy credits" banners |
| AI page builder | `aiPageBuilder.searchPhotos` plus a block-based page builder |
| Community assistant | `communityAssistant.*`: it **drafts replies to student posts and holds them for approval** (`postHeldCommunityReply`, `discardHeldCommunityReply`) |
| Transcription | Marketing and tenant flag; vendor not stated |

### 6.10 Hidden email marketing and CRM `[SEEN in code; routes gated to superadmin, so not sold yet]`
`mail.*` has 62 methods: contacts, tags, **tiers** (with overrides), **segments**, emails, scheduled and test sends, blocked addresses, imports, per-contact history, and **automations**.
- Segment conditions are a tree of `all`/`any` over: saved segment, text search, tier, status, tag, not-tag, source, clicked, added-from, added-to.
- Automation **triggers:** a tag is added, a tier changes, anyone on the list, a date is coming up (with offset before or after, and annual-plan variant), a plan is purchased, manual enrolment only.
- Automations have status draft / on / paused / archived; each enrolment is in progress / finished / left; steps publish as a version; sends respect a configurable **sending-hours window** and a chosen sender (from name, address, reply-to).
- Mailgun does delivery; `runMailJobsNow` is a staff trigger for the queue.
23 routes in total carry `authLevel: superadmin` (mail, automations, segments, tags, community admin, file dashboard, gifts and invitations admin, support admin, instant courses, tenant management). Treat them as **unreleased or internal**.

### 6.11 Assessments and progress
Quizzes (answer, retake, stats, rescoring preview), polls (results), assignments (questions, submissions, per-answer approve/reject, recent submissions). Required answers must be submitted before a lesson can be marked complete. Progress feeds the course health dashboard, certificates, and drip/gated access.

### 6.12 Support and operations back office
`support` (22 methods) and `supportAdmin` (19): conversations with visitors, access requests and proposals (a staff-approved flow for restoring access or sign-in links), a "decisions" queue with briefs, per-site settings (white-label restore, assistant on/off, rollout), course restore/undelete, find-site-by-domain. Ruzuku's small team is clearly leaning on tooling plus the AI assistant.

---

## 7. Side by side (what Ruzuku claims vs the big platforms)

| | Ruzuku | Teachable / Kajabi / Thinkific / Podia / LearnWorlds |
|---|---|---|
| Fees | 0% on every plan | Some take a percent of sales or require their own processor `[CLAIM]` |
| Limits | Unlimited courses and students on Core | Caps on products, contacts or active learners `[CLAIM]` |
| Live | Built-in BigBlueButton + Zoom | Usually Zoom plug-in or none |
| Community | In-course discussions, no separate community product | Mighty Networks, Skool and Circle are community-first |
| Marketing suite | None sold (sales pages, Zapier) | Kajabi has email, funnels, pipelines |
| Branding | White-label only on Pro | Varies |
| Support | AI instant + humans, students supported too | Often criticised in the reviews they quote `[CLAIM]` |
| Weakness | No native email marketing, no affiliates, no native app, Pro needed for brand | Higher price, caps |

---

## 8. Hard to copy vs easy to copy

**Easy (weeks):** the course/module/lesson tree, enrolments, discussions, assignments and quizzes, coupons and bundles, certificates, student profiles, the three price kinds, Stripe checkout, drip scheduling, sales pages.
**Medium (months):** video pipeline (multipart upload, HLS ladder, transcription, captions), white-label custom domains with per-tenant email domain, live meetings (BigBlueButton self-hosting or Zoom OAuth), failed-payment retry and subscription state machine, import/merge tools, the support back office.
**Hard:** 15 years of edge-case polish in billing and access rules, a reputation for support, the SEO footprint (987 pages and the review pages), and the customer base itself.

---

## 9. Is it interlinkable and useful for us?

1. **Direct fit for agency work.** The product's buyers (coaches, yoga and fitness teachers, therapists, clinics) are the same people a Thane/Mumbai agency already reaches with the ATOMZ products. A "white-label course and membership site" is a natural upsell to a gym owner or coaching client.
2. **Build plan.** Sections 3, 6 and 8 are a ready spec for a **white-label course engine MVP**: tenants, courses → modules → lessons, discussions, assignments, three price kinds, certificates, video hosting. Replace Stripe/PayPal with an India-friendly processor; replace BigBlueButton with Zoom/Google Meet links to start. `[INFERRED: payment processor choice for India needs checking]`
3. **Connects to earlier work.** The ListKit blueprint's `SendingEngine` and credit ledger ideas map onto Ruzuku's hidden mail automation and tiers: enrolment and purchase events trigger sequences. The ATOMZ Enquiry Engine can feed leads into a Ruzuku-style course sales page. Remotion personalised welcome videos fit the onboarding automation slot.
4. **SEO playbook worth copying.** The `/for/<niche>` x `/learn/<topic>` page grid plus free calculators plus comparison pages is a repeatable, programmatic content system for any of our own sites. The explicit welcome of AI crawlers in robots.txt is an easy win.
5. **Lesson in positioning.** "Zero transaction fees + unlimited" and "we reply instantly" is a simple, repeatable wedge; the price table is the whole landing page.
6. **Not a cold-email product.** It does not overlap with ListKit/Instantly; it is where the leads from those tools could be sold something.

---

## 10. Not verified or unknown
- Back-end language, framework and database (only the Render host and the RPC shape are visible). `[UNKNOWN]`
- Which AI models and vendors power transcription, the help assistant, the interview agent and community replies. `[UNKNOWN]`
- Whether the LiveKit URL belongs to a product shared with Ruzuku or only reuses a project. `[INFERRED]`
- Exact RPC request and response shapes (only method names and transport were read; no endpoint was called).
- Whether the hidden mail/CRM and Ruzcal products ship soon; their routes are staff-only. `[INFERRED]`
- Internal numbers: revenue, customer count, churn, cost structure. `[UNKNOWN]`
- All marketing statistics and competitor prices are `[CLAIM]`.
- Anything behind login (the real editor, billing screens, the help centre articles beyond its front page).

---

## 11. Sources
Ruzuku pages: ruzuku.com home, /pricing, /features, /changelog, /security, /integrations, /faq, /switch, /nonprofit-pricing, /about, /how-it-works, robots.txt, sitemap.xml. App: courses.ruzuku.com login page, its import map and 373 JS modules, response headers. Help centre front page: support.ruzuku.com. All fetched 19 Dec 2026.

---

## Appendix A: API groups and methods (from client code)

Counts are distinct `group.method` calls found in the shipped JavaScript. Names only; no call was made.

| Group | Methods | Names |
|---|---|---|
| `mail` | 62 | `archiveEmail`, `assignToContact`, `blockAddresses`, `countAutomationMatches`, `countStudentExceptionMatches`, `createAutomation`, `createContact`, `createEmail`, `createSegment`, `createStudentException`, `createTag`, `deleteEmail`, `deleteSegment`, `deleteStudentException`, `deleteTag`, `duplicateAutomation`, `duplicateEmail`, `enrollContactsInAutomation`, `findContactByEmail`, `getAudienceCount`, `getAutomation`, `getAutomationHistoryForContact`, `getAutomations`, `getAutomationsForContact`, `getBlockedAddresses`, `getContact`, `getContacts`, `getEmail`, `getEmailAsSent`, `getEmailRecipients`, `getEmails`, `getEmailsForContact`, `getEnrollmentProgress`, `getSegments`, `getStudentExceptions`, `getWorkspace`, `importContacts`, `listAutomationMatches`, `overrideTier`, `previewEmail`, `publishAutomationSteps`, `removeContactFromAutomation`, `renameEmail`, `renameTag`, `revertTierOverride`, `runMailJobsNow`, `scheduleEmail`, `sendEmail`, `sendTestEmail`, `setAutomationStatus`, `setContactStatus`, `setStudentExceptionEnabled`, `tagContacts`, `unarchiveEmail`, `unassignFromContact`, `unblockAddress`, `unscheduleEmail`, `unsubscribeWithToken`, `updateAutomation`, `updateEmail`, `updateSegment`, `updateStudentException` |
| `courses` | 35 | `copyCourseAsGuide`, `createCourse`, `deleteCourse`, `getCourseAssets`, `getCourseCounts`, `getCourseDeletionStats`, `getCourseFirstEventDate`, `getCourseGuide`, `getCourseModules`, `getCourseOutline`, `getCourseTitle`, `getGuideCourse`, `getGuideTimezone`, `getIsMember`, `getMyCourses`, `getNewCourseLook`, `getPurchasedCourse`, `getSalesPage`, `getScheduledItems`, `getScheduledItemsForStudent`, `getStudentCourse`, `getStudentCoursePreferences`, `getStudentCoursePreferencesWithToken`, `getTenantCourseCounts`, `getV1Redirect`, `publishCourse`, `renameCourse`, `saveSalesPage`, `saveStudentCoursePreferences`, `saveStudentCoursePreferencesWithToken`, `setCourseAccessFormat`, `setLastOpenedAt`, `unpublishCourse`, `unsubscribeFromCourseWithToken`, `updateCourseStyle` |
| `ruzcal` | 28 | `clearIcalShareUrl`, `deleteOverride`, `ensureHost`, `generateIcalShareUrl`, `getAvailability`, `getAvailabilityList`, `getCalIntegrations`, `getCalSettings`, `getEventTypesUsingAvailableTimeId`, `getHost`, `getHostIcal`, `getInitialBookingState`, `getInitialHostPageContent`, `getMonthlyBookings`, `getOverride`, `getOverridesList`, `getPublicCalendarPage`, `getURLSuffixList`, `isURLPrefixAvailable`, `oneClickAutoLogin`, `removeAvailabilityTime`, `replaceEventTypesAvailableSlot`, `saveAvailability`, `saveBlockedTime`, `saveCalendarPageContent`, `saveExternalIcalUrl`, `saveHost`, `updateAvailabilityTimezone` |
| `admin` | 22 | `addStudentToCourse`, `bulkAddStudentsToCourse`, `bulkInviteStudents`, `copyCourseAsAdmin`, `createTenantUser`, `getGiftsAsAdmin`, `getInvitationsAsAdmin`, `getTenantUser`, `getTenantUsers`, `getUserTenants`, `hardDeleteCourse`, `mergeStudentAccounts`, `migrateCoursesAsSuperadmin`, `mimicUser`, `revokeAccountAccess`, `setTenantOwner`, `setTenantUserLevel`, `undeleteCourse`, `unmimicUser`, `updateUserMembershipAsAdmin`, `updateUserPassword`, `upsertTenantUserNotes` |
| `assessments` | 22 | `answerAssignmentQuestions`, `answerPollQuestions`, `answerQuizQuestion`, `getAssessmentQuestions`, `getAssignmentQuestions`, `getAssignmentResults`, `getAssignmentSubmissions`, `getGuideAsessmentPage`, `getGuideAssessmentResults`, `getPollResults`, `getQuizResults`, `getQuizStats`, `getQuizSubmissions`, `getRecentAssignmentSubmissions`, `getStudentsQuizSubmission`, `previewRescore`, `retakeAssessment`, `saveAssessmentPreferences`, `saveAssignmentSettings`, `submitQuiz`, `upsertAssessmentQuestions`, `upsertAssignmentQuestions` |
| `support` | 22 | `askPerson`, `emailSignInLink`, `getAccessPage`, `getConversation`, `getConversations`, `getHelp`, `getHelpSetting`, `getReplyAddress`, `getSignInCodeShown`, `getSignedOutHelp`, `getUnread`, `getVisitorArticle`, `getVisitorConversation`, `getVisitorHelp`, `markRead`, `markVisitorSolved`, `sendToPersonNow`, `sendVisitorToPerson`, `setReplyAddress`, `signInWithCode`, `startConversation`, `startVisitorConversation` |
| `auth` | 20 | `calendarForgotPassword`, `deleteCurrentUserAccount`, `emailSignInLinkForExistingEmail`, `emailVerification`, `forgotPassword`, `getCurrentUser`, `getDataSharingPreference`, `getOneClickUser`, `isEmailTaken`, `login`, `loginWithOtp`, `makeOneClickLink`, `oneClickAutoLogin`, `oneClickLogin`, `registerNewUser`, `sendOtpCodeEmail`, `setDataSharing`, `updateCurrentUserPassword`, `updateCurrentUserProfilePhoto`, `updateUser` |
| `mediaManager` | 19 | `archiveFile`, `createFolder`, `createTag`, `deleteFolder`, `deleteTag`, `findDuplicateFiles`, `getFileUsage`, `getManagedFile`, `getManagedFileCourses`, `getManagedFiles`, `listFolders`, `listTagSummaries`, `markFilesImported`, `moveFiles`, `renameFile`, `renameFolder`, `renameTag`, `unarchiveFile`, `updateFileTags` |
| `supportAdmin` | 19 | `declineCourseRestore`, `dismissDecision`, `findConversations`, `findPersonByEmail`, `findSiteByDomain`, `getActivity`, `getConversationDetail`, `getDecisions`, `getRollout`, `restoreCourse`, `restoreWhiteLabelSetting`, `saveConversationReview`, `sendReply`, `setAssistantEnabled`, `setPerson`, `setSiteSetting`, `setWhiteLabelSetting`, `undoCourseRestore`, `writeDecisionBrief` |
| `meetings` | 18 | `createMeeting`, `createMissingZoomMeeting`, `deleteMeeting`, `deleteMeetingReminder`, `deleteMeetingSlidesFile`, `duplicateMeeting`, `getMeeting`, `getMeetingJoinUrl`, `getMeetingRecordings`, `getMeetingReminderPreview`, `getMeetings`, `getStudentMeeting`, `getStudentMeetings`, `joinMeetingAsGuide`, `moveMeetingToDraft`, `rescheduleMeeting`, `sendMeetingReminderPreview`, `updateMeeting` |
| `upsells` | 17 | `applyPrice`, `applyPrices`, `createUpsell`, `deleteOffer`, `getAppliedPrices`, `getMyProviders`, `getMyUpsells`, `getOfferByPrice`, `getStudentUpsell`, `getUpsell`, `getUpsellStats`, `reorderOffers`, `saveOffer`, `saveUpsell`, `setIsArchived`, `unapplyPrices`, `updateUpsellOpenedAt` |
| `courseAccess` | 16 | `acceptInvitation`, `checkEmail`, `choosePassword`, `getInvitationAddress`, `getInvitationReview`, `getLink`, `getMyInvitations`, `getOptions`, `getPasswordStep`, `getSecureAccount`, `openLink`, `renewLink`, `requestEmail`, `requestPasswordEmail`, `secureAccount`, `signInWithCode` |
| `tenants` | 14 | `checkDomain`, `createTenant`, `emailMyActiveStudents`, `getDomainStatus`, `getMyActiveStudentCount`, `getMyTenant`, `getTenantCourses`, `migrateCourses`, `resetTenantDomain`, `updateTenant`, `updateTenantDomains`, `updateTenantMailgunDomain`, `updateTenantTerminology`, `validateDomain` |
| `ruzcalEventTypes` | 11 | `getEventType`, `getEventTypeCategoriesList`, `getEventTypesList`, `getMessagePreview`, `getMessages`, `getPublicEventTypes`, `saveEventType`, `saveEventTypeCategory`, `sendMessagePreview`, `setCustomMessageContent`, `setMessageMetadata` |
| `guideOnboarding` | 9 | `changeEmail`, `createAccount`, `createCourseFromDraft`, `draftSuggestions`, `getSignup`, `getTemplates`, `getWelcome`, `resendConfirmation`, `saveWelcomeName` |
| `guideOverview` | 9 | `getActivitiesFeed`, `getFirstStudent`, `getHomeState`, `getNumbers`, `getNumbersByDay`, `getPlatformUpdates`, `getSetupCourseParts`, `getToDos`, `recordWelcomeEvent` |
| `supportProposals` | 9 | `approveAccessRequest`, `checkProposal`, `declineAccessRequest`, `getAccessRequests`, `getInvitationLink`, `getProposals`, `getSignInCodeStatus`, `getSignInLinkStatus`, `requestAccessRenewal` |
| `ruzcalForms` | 8 | `getEventTypeFormResponses`, `getFormResponses`, `getFormUserEventResponses`, `getForms`, `getFullForm`, `saveCalendarFormResponses`, `saveForm`, `upsertFormQuestions` |
| `communityAssistant` | 7 | `deleteCommunityReply`, `discardHeldCommunityReply`, `editCommunityReply`, `getCommunityAssistant`, `postHeldCommunityReply`, `setupCommunityAssistant`, `updateCommunityAssistant` |
| `courseCheckout` | 7 | `getCourseCheckoutState`, `getProvisioningState`, `noteClosedCheckout`, `provision`, `purchase`, `purchaseUpsell`, `reportClientError` |
| `lessons` | 7 | `copyLesson`, `createLesson`, `deleteLesson`, `getFullLessonState`, `getLesson`, `getStudentProgress`, `saveLesson` |
| `myCorePayments` | 7 | `getAccountWarning`, `getCorePurchases`, `getCoursePurchase`, `provisionGuideAccount`, `provisionInstantCourseCredits`, `purchase`, `trackUpsellBounces` |
| `profileFields` | 7 | `getCourseProfileFields`, `getProfileFieldDefinitions`, `getStudentProfileFields`, `markAsComplete`, `saveCourseProfileFields`, `saveProfileFieldDefinitions`, `saveStudentProfileFields` |
| `ruzcalEvents` | 7 | `cancelEvent`, `createEvent`, `getEvent`, `getEventsInRange`, `getMyAgenda`, `rescheduleEvent`, `updateEventLocation` |
| `branding` | 6 | `create`, `getBrand`, `getBrands`, `getFontsAndColors`, `remove`, `update` |
| `guideCalendar` | 6 | `ensureFeedUrl`, `getCalendar`, `getMeetingDetails`, `getModuleDetails`, `getSiteMeetings`, `resetFeedUrl` |
| `courseSettings` | 5 | `archiveCourse`, `getNotificationsSettings`, `setCourseMembershipLimits`, `setNotificationSettings`, `unarchiveCourse` |
| `gifts` | 5 | `acceptGift`, `getGift`, `getGiftState`, `getMyGifts`, `validateGift` |
| `guideBundles` | 5 | `addCourseToBundle`, `createBundle`, `getBundleChoiceDetails`, `getBundleChoices`, `getBundleSummaries` |
| `invitations` | 5 | `acceptInvitation`, `getInvitationAllowance`, `getInvitationFollowups`, `getInvitationState`, `getInvitations` |
| `members` | 5 | `getCourseMember`, `getCourseMembers`, `getMemberFeed`, `getMentionAutocomplete`, `loadSignups` |
| `modules` | 5 | `createModule`, `getFirstLesson`, `reorderLessons`, `reorderModules`, `updateModule` |
| `payments` | 5 | `getCouponByCode`, `getPrice`, `getPurchases`, `getStripeClientConfig`, `syncStripePurchase` |
| `prices` | 5 | `createPrice`, `getCoursePrices`, `getProductPrices`, `initForCourse`, `updatePrice` |
| `storefront` | 5 | `getCoupons`, `getCourses`, `getPrices`, `load`, `save` |
| `accounts` | 4 | `getIntegrations`, `getMyProductPurchases`, `getTotalEnrollmentCount`, `setCollectAddress` |
| `appSumoActivation` | 4 | `exchangeCode`, `getClaim`, `redeem`, `signUp` |
| `checklist` | 4 | `completeStep`, `getShareCourseData`, `setStatus`, `undoSkippedStep` |
| `domains` | 4 | `addAccountDomain`, `getAccountDomains`, `removeAccountDomain`, `setDefaultAccountDomain` |
| `google` | 4 | `beginOAuth`, `disconnect`, `finishOAuth`, `listCalendarEvents` |
| `notifications` | 4 | `getAnnouncementBody`, `getNotifications`, `getUnreadNotificationCount`, `saveLastViewedNotification` |
| `subscriptionStatus` | 4 | `cancelPurchase`, `getActiveSubscriptions`, `keepPurchase`, `updateShouldDisableAccessWhenCanceled` |
| `auditLogs` | 3 | `getCourseAuditLogEvents`, `getUserAuditLogEvents`, `getUserRecentErrors` |
| `billingAdmin` | 3 | `addNote`, `getBillingSummary`, `saveOutsideBilling` |
| `certificates` | 3 | `getCertificate`, `getCertificateForEdit`, `saveCertificate` |
| `fileDashboard` | 3 | `deleteOriginal`, `getDashboardStats`, `getOriginalDeleteTargets` |
| `files` | 3 | `makePublic`, `saveCaptions`, `setVideoPoster` |
| `planScreen` | 3 | `changePlan`, `loadPlanScreen`, `previewChange` |
| `stripeConnect` | 3 | `disconnectStripe`, `getStripeConnectUrl`, `getStripeSummary` |
| `zoom` | 3 | `createZoomAccount`, `disconnect`, `getZoomAccount` |
| `calendarCheckout` | 2 | `provision`, `purchase` |
| `closedCheckoutNotices` | 2 | `getStopNotices`, `stopNotices` |
| `courseOverview` | 2 | `getCourseStats`, `getRecentSignups` |
| `instantCourses` | 2 | `getAll`, `getInstantCourses` |
| `pricingTable` | 2 | `getCalendarPricing`, `getCorePricing` |
| `siteBilling` | 2 | `getSiteBilling`, `getSiteBillingDetails` |
| `supportArticles` | 2 | `getArticle`, `searchArticles` |
| `aiInterview` | 1 | `saveInterview` |
| `aiPageBuilder` | 1 | `searchPhotos` |
| `appSumoBilling` | 1 | `getMyPlan` |
| `chats` | 1 | `findRoom` |
| `comments` | 1 | `getCommentLikes` |
| `coupons` | 1 | `loadCoupons` |
| `discussions` | 1 | `getCategories` |
| `errorReports` | 1 | `sendErrorReport` |
| `manageSalesPage` | 1 | `getInitialState` |
| `manageStudents` | 1 | `syncExpirationDates` |
| `search` | 1 | `getCourseSearch` |
| `until` | 1 | `adjust` |

The group `value` (one call, `toLowerCase`) is a false match and is excluded; `until.adjust` is probably one too, so the true total is about 536. Groups whose screens are staff-gated in the code: `admin`, `supportAdmin`, `billingAdmin`, and the `mail` workspace (see 6.10).
