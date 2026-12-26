# Flowlytix Money (money.flowlytix.co)

Personal money-planning web app, live with paying customers. Owner: Sompob (flowlytix@gmail.com). The owner is
not a developer: explain changes in plain words, and give click-by-click steps for anything he must do in a dashboard.

## How it's built and deployed
- `index.html` is the whole app (one file: HTML, CSS, JS). `pro.html` + `pro-img/` is the sales page at /pro.
- `worker/` is the only server code (Cloudflare Workers): `index.js` (plan check, Stripe checkout/portal, pricing,
  feedback, security headers, finance.flowlytix.co redirect), `auth.js` ("stay signed in" cookie), `headers.js`,
  `analytics.js` (Google Analytics tag + Google Tag Manager container added to every page's `<head>`, both waiting for cookie consent; `GA4_ID` and
  `GTM_ID` live only there; GA4 is not set up again inside GTM, or visits count twice),
  `gold.js` (`/api/gold`: Thai gold price from the Gold Traders Association page classic.goldtraders.or.th, 96.5% bar and
  ornament buy/sell, cached 10 min for everyone, public, no sign-in; 502 if the page changes rather than a wrong number),
  `funds.js` (`/api/funds/nav`: official fund NAVs from the SEC Thailand Open API for tracked funds; receives fund codes only),
  `survey.js` (survey.flowlytix.co: `survey.html`, POST `/api/survey` into the D1 database `SURVEY_DB`; the owner reads
  answers on support.flowlytix.co/admin › Survey).
- **Owner pages live on support.flowlytix.co/admin (owner, 1 Nov 2026), not in the app.** Survey, Money sign-ups, Template list and
  the Dashboard read this Worker's data ONLY through the private entrypoint `Admin` (`worker/main.js` = wrangler main, default =
  `worker/index.js`; routes in `worker/admin.js`: /survey, /survey/review, /leads, /leads/delete, /signups, /stripe). The support
  Worker has a service binding `MONEY` to it and checks its admin token first. There is no public address for owner data any more
  (the old /api/survey/results, /review, /api/template/leads, /delete, /api/signup-log/stats are gone); /survey-results,
  /admin/signups, /admin and survey.flowlytix.co/results redirect to support.flowlytix.co/admin. Deploy Money before support when
  `Admin` changes. `/stripe` returns subscriptions + paid invoices without emails, names or Stripe IDs (`test` = owner/PRO_EMAILS).
- **Anonymous step counter** (`flxStep(step)` in index.html; same inline snippet in pro.html and template.html): each funnel step
  counts once per browser (`flx_st:<door>:<step>`) → `navigator.sendBeacon` to `https://support.flowlytix.co/api/track` (in CSP
  connect-src) with product, step, door, `flxSrc()` (first-touch utm_source, else referrer domain, else direct), lang, phone/computer.
  Never IDs, emails, figures or cookies. Not from the sample (except "sample"), never after an owner signs in (`flx_notrack`), and
  `?notrack=1` switches it off for a browser. Steps: visit (gdGate), sample, qs_open/qs_2/qs_3/qs_result/qs_save (via `qsEv` →
  `FLX_EV`), signin (gdConnect), signup (new Sheet), signin_back (existing Sheet), ready (welcome done / quick plan saved), checkin,
  pro_click, checkout, work_logged, tpl_visit, tpl_lead, tpl_import, pro_visit, chk_visit / chk_start / chk_done / chk_plan (check.html)
  and chk_signup (a new Sheet after "Plan my year" on /check: `fx_from_check`, set by check.html, used once in gdFindOrCreate). The list of accepted steps is `FUNNELS` /
  `EXTRA_STEPS` in flowlytix-support `worker/config.js`: a new step goes there AND here. Checkout also sends `src` + `door`, stored
  on the Stripe subscription metadata, so the Dashboard shows which channel brings paying customers.
- `signups.js` = **anonymous sign-up log** (when new people sign up and which channel, never who). The app sends POST
  `/api/signup-log` once per NEW Sheet (`suLog` in `gdFindOrCreate`, right after the CompleteRegistration/`sign_up` line; guard
  `fx_su:<sheetId>`; fetch keepalive, fire-and-forget). Signed-in only (Google token, like /api/licence); `LEAD_LIMIT` rate limit with
  hashed keys. Table `signups` in `SURVEY_DB` (made on first use): created_at, product, utm_source/medium/campaign/content,
  referrer_domain, has_fbclid, lang, device, owner, door (`money` | `work`: signed up through money.flowlytix.co/work, `suDoor()`;
  the column is added to an older table by an ALTER on first use). The email is READ only to set owner = 1 (owner accounts + PRO_EMAILS) and never
  stored. **Never store** email, name, Google ID, Sheet ID, IP, user agent or any figure. First touch: every page (index, pro,
  template) saves the UTM tags + referrer DOMAIN + has_fbclid (never its value) in `localStorage.fx_first_touch` on the first visit
  (a later visit with UTMs replaces one without), so it survives the Google redirect. Owner view: support.flowlytix.co/admin ›
  Money sign-ups (`Admin` /signups; owner/test rows hidden unless ticked).
- Hosting: Cloudflare Worker `flowlytix-money`. **Every push to `main` deploys automatically within ~1 minute.**
  Merge to main only when the change is tested; the site has real customers.
- `api/` and `vercel.json` are the old Vercel version, kept briefly as backup. Don't edit them.
- `.assetsignore` keeps code, tests and config from being served publicly. Add new non-public folders there.
- SEO: `worker/seo.js` adds the search and share tags to /, /pro, /template and /work on the way out (never the survey): title,
  description, canonical, hreflang en/th/x-default, share picture (`og/<page>-<en|th>.jpg`, 1200×630, made from the logo + real
  sample-data screenshots; /template keeps its own), Twitter card, structured data on / (SoftwareApplication), and for / and /work a
  short readable summary inside `#app` (`.seo-pre`, same for everyone, replaced when the app starts; hidden for signed-in people by
  the `html.rt` head script). **The Thai address of every page is `?lang=th`**: index, pro and template read it first; the EN/ไทย
  switch drops it so the person's choice sticks. Wording lives in seo.js; the home page leads with the landing's promise (owner, 19 Nov 2026):
  "No more surprise bills · Flowlytix Money salary planner" / "หมดห่วงเรื่องบิลอีกต่อไป · Flowlytix Money วางแผนเงินเดือน". `sitemap.xml` lists both languages of each page with
  alternates (submitted in Google Search Console, domain property flowlytix.co); `robots.txt` points to it (Cloudflare's managed
  content-signal lines are added above ours). A new public page goes in seo.js AND sitemap.xml.
- `templates/flowlytix-yearly-bills.xlsx` = the free "Yearly bills" template (money.flowlytix.co/templates/...), built by
  `node tools/template-xlsx.mjs` (no packages; rebuild after editing the script, commit both). Tabs: Read me (EN/TH + Money/Pro
  link), Bills (Item, Category, How often, Amount, First due month, End month = Money's plan item fields; bilingual dropdown
  "Annual / รายปี"; samples tagged "(sample, delete me)"), Income, Year view. **The template shows the problem, Money solves it:**
  it only adds up (bills due per month vs income, red when bills > income). Never add set-aside, running balances, shortfall
  forecasts or "save X a month" to it.
- `template.html` = money.flowlytix.co/template (EN/TH, /pro style): what the template is, pictures of it (`templates/preview-*.jpg`,
  rendered from the real file with sample figures only), and the form: email + a SEPARATE, unticked "news and tips" box (Thai
  PDPA), hidden bot field `website_url`. POST `/api/template/lead` (`worker/leads.js`, table `template_leads` in `SURVEY_DB`, made on
  first use; one row per email, latest tick wins, `news_text` = wording version) → download button. Rate limit: `LEAD_LIMIT`
  binding, 5/min per connection and per email. On success, once per browser: Meta `Lead` + GA4 `generate_lead`, never the
  email. If our server fails the file is still given. `IMPORT_LIVE` in template.html switches the next step to the app's import.
  Owners: support.flowlytix.co/admin › Template list (`Admin` /leads, CSV with a news_ok yes/no column, Delete with a confirm →
  /leads/delete, for deletion requests). Only email news to rows with news = yes.
- Import from my template (Setup, `importPanel`; welcome screen tick `#onbImp`; `/?import=template` from the template page →
  `goImport` opens Setup there): the .xlsx/.csv is read IN THE BROWSER (`impUnzip` with the browser's DecompressionStream, no
  library; `impParse` → `impCheck`), never sent to our server. Columns found by header (EN/TH), else A–F. Reads the bilingual
  "Annual / รายปี", English or Thai alone, spreadsheet dates, "Mar 2027", 1/3/2027 (day first), มี.ค. 2570. Preview first:
  ready / needs fixing (plain reason) / already in your plan (exact duplicate: name, category, how often, amount, months) /
  sample rows skipped ("(sample, delete me)"). New categories: the person picks the group (`impGroupGuess` default). Add =
  same as + Add item (set-aside empty, so Bills ahead shows what isn't covered); never changes or deletes anything. Free plan, no paywall.

## Support
- Help centre: **support.flowlytix.co** (repo `flowlytix/flowlytix-support`: tickets, status page and incidents, help articles).
  The ? menu's "Contact support" opens `https://support.flowlytix.co/ticket?product=money&lang=<en|th>`.
- Public support email: **support@flowlytix.co** (`SUPPORT` in index.html; pro.html footer). Cloudflare Email Routing
  forwards it to flowlytix@gmail.com. `OWNERS_UI` / `OWNER_EMAILS` stay on the Gmail address (they are logins, not contact).
- The survey has a `support` product (feedback on the help centre and tickets). support.flowlytix.co links to it with
  `?product=support&from=support` or `&from=ticket:FLX-...` after a ticket, so Survey results show which ticket it was about.

## Settings (Cloudflare › flowlytix-money › Settings › Runtime variables and secrets — never in code)
`PAYWALL` (on/off) · `PRO_EMAILS` (free Pro, comma-separated) · `STRIPE_PRICE_ID` (founding ฿490/year, first
`FOUNDING_LIMIT`=100 members) · `STRIPE_PRICE_REGULAR` (฿890/year after that) · `STRIPE_PRICE_MONTHLY` (฿99/month, offered
next to yearly; empty = yearly only) · `STRIPE_PRICE_2Y` (฿880 every 2 years, founding, counts as a founding place) · `STRIPE_PRICE_2Y_REGULAR`
(฿1,600 every 2 years; both empty = no 2-year plan) · `STRIPE_PRICE_LEGACY` (old prices people still pay, e.g. the first ฿199 founding price,
comma-separated: they stay Pro and count as founding places) · `TRIAL_DAYS` (default 30, 0 = off) · `PICKER_KEY` (Google Drive picker browser key; empty = no Drive button) ·
secrets `STRIPE_SECRET_KEY`, `GOOGLE_CLIENT_SECRET`, `SEC_API_KEY` (fund prices). Owner accounts flowlytix@gmail.com and aronsodacan@gmail.com
are always Pro. Never ask for or print secret values.

## Codes, partners and referrals (owner, 10 Nov 2026: the agreed offer; change only with the owner)
| Plan | Founding (first 100) | Regular | Codes / referrals |
|---|---|---|---|
| Monthly | ฿99 | ฿99 | never |
| 1 year | ฿490 | ฿890 | yes |
| 2 years upfront | ฿880 | ฿1,600 | yes |
| Who | Gets |
|---|---|
| New customer with any code (never paid before; yearly or 2-year) | 20% off the first year: ฿392 / ฿712 for 1 year; ฿792 / ฿1,422 for 2 years (20% of its first year = 10% of the payment) |
| Partner code (`kind` partner) | 25% of what the customer paid for their first year (2-year ÷ 2), after the refund window (`REFUND_DAYS` 11 calendar days ≈ 7 working days), refunds earn nothing; first year only; the owner pays by hand from ฿300 owed |
| Friend / client code (`kind` friend) | the 20% discount only |
| Member referral (paying yearly / 2-year members only, never monthly or in the trial) | 20% of a year of their own price off their next renewal per friend who pays (฿98 / ฿178; ฿88 founding 2-year), max 3 friends per renewal (more carry over); a friend counts after the refund window, still subscribed, not refunded, and not paid with the member's own card; a member can't use their own code (`code_own`) |
Code (`worker/referral.js`): codes live in D1 `ref_codes` (code, kind, label = owner-only note, active), payouts in `ref_payouts`; Stripe coupons
`flx-y1-20` (20%) and `flx-y2-10` (10%), "repeating 6 months" so they hit the first payment (now or after the trial) and never a renewal;
made by the server on first use. Checkout (`/api/checkout` {billing year|2year|month, code}) checks the code server-side, refuses monthly
(`code_not_monthly`), unknown/switched-off (`code_invalid`) and people who paid before (`code_new_only`, `everPaid`); stores only
`ref_code` / `ref_kind` / `plan` on the subscription; Stripe's own promotion-code box is OFF (owner: codes are typed only in Money). `GET /api/code?c=` = {ok, pct} only.
A `?code=` link on any page (index, pro, template, check) is kept 30 days in `localStorage.fx_ref`. App: Setup › Your plan picker
Yearly / 2 years / Monthly (`billPick`, `y2Amt`), "Have a code?" (`refRow`, `refApply`), the button shows the price with the code (`codeAmt`).
/pro shows the 2-year line (`y2line`), a "Have a code?" box (`codeForm`, checks /api/code, saves `fx_ref`) and a code banner (`codeline`). Owner: support.flowlytix.co/admin › Partners (Admin `/partners`,
`/partners/create|toggle|payout`): add codes, per code started / paying / received / earned / waiting / paid out / owed, record payments.
Member referrals: `GET /api/referral` (signed in) makes the member's random code (`M` + 6, D1 `ref_codes` kind member, `owner` = their
subscription) and returns {code, each, cap, renewal, paid, waiting, rewardNext}; app card "Invite friends" (`inviteCard`, `refMeLoad`,
Share / Copy link `money.flowlytix.co/pro?code=…`) in Setup › Your plan. The DAILY job (`scheduled` → `referralRewards`, wrangler.jsonc
`triggers.crons` 01:17 UTC) credits members whose renewal is ≤ `REWARD_DAYS` (10) away: one negative Stripe invoice item on their
subscription ("Referral reward: N friends"), friends marked `ref_counted` in Stripe metadata, D1 `ref_rewards` (code, renewal, friends,
amount) so a re-run never pays twice. Admin › Partners shows member referrals as one summary, never per member.

## Product rules
- **Money Basics + Tools** (owner, 19 Nov 2026: "not easy to use… hide them and let people add them, like plugins"). Basics, always there:
  Home (greeting, take-home split, To do / Needs attention, Getting started, Bills ahead, Pocket plan), Plan (Bills ahead, Pocket plan, the
  table), Month-end, Salary & Tax (the only place to set take-home), How to use, Setup. Everything else is a tool in `TOOLS` (key, pages
  `tabs`, picture, name, one line, Free/Pro note), switched on in `config.tools {key:true}`: cards (Credit cards page, Card spending table,
  Debt card), networth (Net worth page + card), goals (Goals cards), afford (page + Home card), health (Health Score card), compare (How your
  money is changing), insights ("Charts & insights": KPI row, Cash flow, Plan vs actual, Insights, Where your money goes, Salary & Tax and Year
  plan cards), overview (Overview page), import (Month-end Import spending), loans (Loans page), work (Work log). `T(k)` gates a card,
  `tabOn(tab)` a page (`TOOL_OF_TAB`); a page reached while its tool is off shows `toolGate` (Add this tool). Remove only hides; nothing is
  ever deleted (toast with Undo). Tools page = tab `tools` (`renderTools`: Always here, Your tools, Add more tools, "Suggested for you" from
  `toolSuggest`; Help & videos opens the old More sheet). Phone bottom bar: Home · Plan · Month-end · **Tools** (Net worth moved into Tools;
  `TAB_CORE`). Desktop sidebar: a Tools button; pages of tools that are off are hidden (`toolsNav`, empty group labels too). Existing setups:
  `toolsMigrate` (in `normalize`, once, `config.toolsV`) switches on what they already use (`toolsDetect`; insights, overview and health on).
  New setups: `newConfig` → Basics (+ work for the /work door); quick start (`qsCommit`) → Basics + cards when a card category was ticked
  (owner choice C). Sample: cards, networth, goals, health, afford, compare. Work-only setups are never gated. Tours skip steps on pages
  that are off (`tourGo`).
- **Cookie banner (Flowlytix rule, owner 2 Nov 2026: every Flowlytix site and app asks before any tracking; Thai PDPA).**
  `consent.js` (root; KEEP IDENTICAL to flowlytix-fit/consent.js; same wording, look and cookie as flowlytix.co's theme banner):
  Accept all / Reject all (equal weight) / Choose (Essential always on, Analytics, Advertising; only the categories the page has).
  Choice in cookie `flx_consent` = `a<0|1>m<0|1>.<time>`, 180 days, domain .flowlytix.co, so one choice covers every Flowlytix site.
  Tracking tags wait as `<script type="text/plain" data-flx-c="analytics|marketing" [data-flx-src]>` and run only when allowed:
  `worker/analytics.js` adds to every HTML page (app, /pro, /template, /work, survey) the consent-mode default (all denied) + `gtag`
  stub, GA4 (analytics), GTM (analytics or advertising) and `<script src="/consent.js" defer data-product=…>`. Meta Pixel in
  index/pro/template: only the fbq queue runs; the fbevents.js loader waits for Advertising; no `<noscript>` pixel (it would track
  without asking). Events (pxOnce, qsEv) queue in the page and are sent only after a yes. "Cookie settings" (`data-ck-open`,
  `CK_LINK`) in the legal links, the landing help lines, the More sheet, /pro, /template and the survey footer. NOT behind consent
  (essential / no cookie): sign-in, the app, Flowlytix's anonymous step counts (flxStep), the sign-up log. A new tracker = add it
  as a waiting tag, never as a normal script.
- Users' money data lives only in their browser and their own Google Sheet (Drive `drive.file` scope). The server
  never receives figures. Keep it that way; the privacy policy on flowlytix.co promises it.
- Signed-out landing (`gdGate`, `body.landing` hides the sidebar, header and FABs; light pastel design by default, navy in dark mode). **One promise,
  fewer doors** (owner, 19 Nov 2026): brand, the promise `.ld-promise` "No more surprise bills." / "หมดห่วงเรื่องบิลอีกต่อไป" (owner's Thai) + one line on what Money does, ONE main button
  (Start free → the 2-minute quick start, with "Already use Money? Sign in with Google" + the trust line), the trust card, Explore with sample
  data, the 1-minute intro video, then a small "Also free" row `.ld-more` (2-minute money check /check, OT & leave log /work, Excel bills
  template /template). No feature chips; don't add more big doors. The 1-minute intro video
  (`videos/0-intro-en|th.mp4`, landscape, in `VIDEOS` but not in the How to use grid; recorded with scratchpad stage.html +
  synthesized music), contact (support ticket + support@) and legal links.
  **Friendly + trusted** (owner, 3 Nov 2026: research found people fear Google sign-in = spam or file access, and Flowlytix is unknown):
  a row of our own drawings above the wordmark (`.ld-pics`, Money: wallet, piggy, calendar, plant; /work: clock, calendar, payslip;
  gentle float, off with reduced motion) and, right under the sign-in buttons on both landings, the **trust card** `TRUST_CARD()`
  (shield drawing + 3 ticks): only the one Sheet it creates, called "Flowlytix Money"; no spam, sign-in adds you to no email list,
  Google only shares the email to find your Sheet and plan; Flowlytix keeps no copy of your figures, remove access anytime in
  Google Account › Security. Every line must stay true (scope drive.file + openid email; the email is never stored or mailed).
- **Money habits check** (`check.html` = money.flowlytix.co/check, owner 6 Nov 2026; EN/TH, no sign-in, no email): makes people see they
  really need Bills ahead and the rest with THEIR numbers, calmly, never by fear. 10 tap questions (`QS`, 2 per area: Yearly bills,
  Payday plan, Looking back, Cards & loans, Safety & goals; 2 / 1 / 0 points) + optional numbers (take-home, the yearly bills list `BILLS`
  = the SAME keys, amounts and months as the app's `QS_YEARLY`). Result: money style by total (`STYLES`: The Planner 17+, The Juggler 12+,
  The Fire-fighter 6+, The Fresh Starter), the bills in 12-month bars with the heaviest month and its % of take-home and the set-aside a
  month, then each area ok / watch / fix first (`status`; heavy month ≥50% of pay and not already set aside = fix first) with what
  happens (`RISK`, facts only, e.g. card interest up to 16%) and the Money feature that fixes it (`FIX`). "Plan my year with these
  numbers" writes `fx_qs` (v:1) and opens `/?quick=1` → the app starts the quick start filled in (`goQuick`, merged over `qsFresh()`).
  Share = money style only. Answers never leave the browser; analytics (after consent) only check_start / check_complete {style} /
  check_plan_click / check_share. Landing banner `.ld-check` links to it. In seo.js + sitemap (`og/check-en|th.jpg`).
- **The Flowlytix tiger (mascot, owner 6 Nov 2026)**: ONLY `brand/flowlytix-tiger.webp` (the owner's tiger in a green hoodie,
  see-through background). Resize, crop or pad it (`mascot/tiger-160|320|640.webp`); never redraw, generate, recolour or change it.
  Owner (6 Nov 2026): use it in different ways as long as it stays this tiger: crops (`tiger-head-96|192` avatar, `tiger-peek-320` head and
  shoulders peeking over a card's top edge), mirrored, and with a speech bubble (`tigerSay(text)` in the app, `tsay` on /check: one short,
  kind line). Used on: /check (intro, a line at questions 1, 6, 10 and the numbers step, the result mirrored, peeking over the plan card),
  the landing (peeking over the trust card, the check banner), the quick start (a tip per screen, `QS_TIPS`), Dashboard greeting
  (`dh-tiger`) and To do when everything for the month is done.
  **Money style tigers** (owner's own pictures, 6 Nov 2026; same rule: resize/crop only): `brand/flowlytix-tiger-planner|juggler|firefighter|starter.png`
  → `mascot/style-<k>-320|640.webp`, shown on the /check result for that style (`STYLES[].k`) and attached to "Share my money style" when the
  phone can share files. The Planner picture has "The Planner" printed on its notebook (English in both languages, it's the name).
- **Quick start "Plan my year in 2 minutes"** (before sign-in; the landing's main button `qsOpen`; signed-in people never see it):
  4 screens (`qsView`): 1 take-home + payday, 2 monthly checklist, 3 yearly cards (amount + month), 4 "Your next 12 months" (bar per
  month = money left after that month's bills, short months red "short ฿X", Pocket plan = each yearly bill's set-aside a month) →
  "Save to my Google Drive" (`qsSaveGo` → `gdConnect`) + the trust line, or "See a sample person instead". Back and "Skip, I'll fill
  in later" (`skip1..3`: that step is left out) on every screen. Answers live only in `localStorage.fx_qs` until sign-in.
  **Starting amounts: `QS_MONTHLY` / `QS_YEARLY`** (edit there). The plan builder (`qsBuild`, `qsSummary`, between the "quick start:
  plan builder" markers, tested by `node tests/quickstart.test.mjs`) makes a normal config + items: Monthly items (set aside every
  month), Saving = Keep, yearly = Annual with `due` = next time that month comes, reserve = amount ÷ months until due, then ÷ 12;
  take-home in `config.income[m].salary` for 24 months; groups Living, Bills, Sinking fund, Transport, Family, Saving. Untouched
  amounts / unpicked months → `assumed: true` + `assumedWhat` amount | month | both (Plan row pill "Check this amount").
  After sign-in (`gdAfterConnect`): a READY quick plan goes into a NEW / empty Sheet (`qsCommit` → `gdPush`) and the browser copy is
  cleared; if the account already has a Money Sheet it asks first (`qsChoiceView`): Keep your existing plan (default, nothing
  written) or Replace (two taps). Never mixed. CompleteRegistration / sign_up and the sign-up log still fire when the Sheet is made.
  No take-home (owner, 19 Nov 2026: "short ฿13,100" in every month looked alarming and wasn't true): Next on screen 1 with no pay asks once
  (`payAsk`, `.qs-ask`; a second Next or Skip goes on), and screen 4 without pay shows the bills per month in grey (`.qs-bar.bill`), never
  "short", with a take-home box + "Show what's left each month" (`qsPay4`).
  Analytics (no figures): quick_start_open, quick_start_step {step}, quick_start_result, quick_start_save.
  Trust line `TRUST()` under every Google sign-in button (landing, /work, Reconnect, /pro CTAs `.trust`): "Money can only open the
  one Sheet it creates. It can't see your other files, and Flowlytix keeps no copy of your figures."
- **Pocket plan** (`pocketCard`, Plan under Bills ahead, Dashboard compact top 3; free): one card per Annual / Twice a year / Quarterly /
  One-off item (not goals) with its next due month (`pocketItems`): "Set aside ฿X / month until <due>" (= the plan's set-aside this
  month), set aside so far (balance before this month + this month's set-aside; "Ready to pay this month" / "Due this month: ฿X still to set aside" in the due month), "฿Z short by <due>" when the plan won't cover it; total at the top = "Move ฿Y to
  your savings pockets this month". Each bill also shows **Planned ฿X (Y%) by <due>** (what the plan will have set aside by then) next
  to "set aside so far", a two-tone bar (striped = planned, solid = set aside) and a "fully planned" badge when nothing is short (owner,
  3 Nov 2026: money planned for a later month is ready in the plan). Goals (`goalRow`, `goalStats.planPct` / `full`) work the same way:
  "Planned ฿7,500 (100%) by Dec-26 · set aside so far ฿0 (0%)" and the badge "fully planned" instead of "on track". The ONE place a bank is named: the tip "e.g. MAKE by KBank Cloud Pocket" (no links, nowhere else).
- **Add to my calendar** (.ics made in the browser, `calDownload` → data: link; **hidden on iPhone/iPad** (`CAL_IOS`: owner tested 3 Nov
  2026, Safari neither opens nor shows the file, so `calBtn` returns nothing and Setup › Calendar reminders is not shown there); no server, no calendar permission; builder `icsBuild`
  between the "calendar files: builder" markers, tested by `node tests/ics.test.mjs`): Month-end check-in (`calCheckin`, monthly on
  the budget period's last day at 20:00 Bangkok, link `/?tab=monthend`; button "Remind me every month" by the Month-end title),
  yearly bills (`calBills`, all-day 7 days before the due period starts, alarm 09:00, repeats with the item; Pocket plan button),
  credit card due dates (`calCards`, monthly on each card's due day at 09:00, alarm the day before; "Card due dates" panel on Credit
  cards stores `config.payoff.debts[acc].due`). All three also in Setup › Calendar reminders. Fixed UIDs, so re-adding updates.
  `/?tab=<page>` opens that page (calendar links).
- **Installable app (PWA)**: `manifest.webmanifest` (name Flowlytix Money / short Money, navy theme, `icons/` 192, 512, maskable,
  apple-touch-icon), `sw.js` = app shell only: "/" and "/work" network-first with the saved copy offline, icons + manifest cache-first;
  NEVER /api/ or other sites (Google sign-in, Drive, Sheets, analytics). Bump `CACHE` when the shell list changes. Home-screen prompt
  (`a2hsMaybe`, `#a2hs`): from the 2nd visit (`bp_visits`, once per session), signed in, not installed, not sample; iPhone = Share →
  Add to Home Screen steps; Android/Chrome = Install button (`beforeinstallprompt`); × hides it for good (`bp_a2hs_off`).
- Welcome screen (`renderOnboarding`, a Google account with no Flowlytix sheet): says "Signed in as <email>" with
  "Use another Google account" (`onbSwitch`: sign out, then Google's account chooser), so a wrong account isn't mistaken for lost data.
  Typing a payday after the 1st moves "First month to plan" to the budget month today is in (payday 28 on 28 Oct → Nov), unless
  the person picked a month (`onbStart` `data-touched`), so the first month never starts before the salary that pays for it.
  `#onbWhen` (`onbWhenText`) says it plainly as they type: first month + dates, which salary pays for it, no need to plan earlier
  months, and that Salary & Tax fills Jan–(payslip month − 1) from the monthly salary for the yearly tax.
- Sync between devices: every change saves itself ~2.5 s later (`gdChanged` → `gdPush`; only Month-end has a Save button).
  Coming back to the tab/app, focus, and every 2 min while visible, `gdCheckRemote` reads `_data!A1` (`updatedAt`) and loads a
  newer copy (never while someone is typing). `gdPush` checks it first too, so a stale device never writes over a newer copy:
  it loads it, or shows "Two versions found" if this device also has unsaved changes.
- Free: plan any month; balances/shortfalls only this month + 2. Pro: every month ahead, card & loan pay-off,
  next month's plan. 30-day no-card trial once per Google account.
- Tracked funds (Net worth): value = units × NAV, like gold. Filled in only for months up to the current month; later
  months are never touched. Free: 2 tracked funds update; Pro: all funds + Fund growth chart. Plan: `docs/plan-fund-prices.md`.
- Gold (Net worth): value = weight × buy-back price. This month's price fills itself from `/api/gold` (bar buy-back, `goldRefresh`,
  on the Net worth page, at most every 10 min) while empty or still automatic (`config.goldAuto[m]`, shown teal); a typed price wins.
  Earlier months keep their last price. Empty "Invested so far" carries the last cost forward (shown as the placeholder).
- **Record a sale** (Net worth › gold ↳ Weight row button, `goldSalePanel` / `goldSell` / `goldUnsell`; owner, 19 Nov 2026): weight sold,
  money received, date, the category the money goes to (default: an Investment category named gold/ทอง, else the first Investment, else
  Saving). Weight drops by the sold amount in the sale's budget month (and in later months typed separately); Invested so far drops by the
  same share of the cost; the money goes into `config.sales[m]` and comes into the category as money in (`saleIn`, added in `walletFlows`
  and `availW`; shown as "+฿X from a sale" via `mvNote`). Never income (no tax) and never negative spending; not counted as saving.
  The toast gives the gain or loss (money − cost of what was sold) and Undo; each sale keeps a snapshot (`undo`) so Undo restores every number.
- Move money and Record a sale can use the **salary / income account** (`SAL` = "__sal", `mvName`, `isCatOrSal`; owner, 19 Nov 2026: "move
  18,120 back to salary"): `salIn(m)` (moves in − out + sales into it) is added in `salBefore`, shown as "+฿X moved in" under Expected. After a
  move counts like any other (below).
- **A move changes balances, never spending** (owner, 19 Nov 2026: "update automatically and let me edit"): `addMove` stores `fx` false, so
  both balances (Left now / Balance now, salary account) change straight away, also in a month already saved; unsaved typed boxes shift
  with it (`mvDraftShift` on `meDraft`). The toast shows each balance before → after (`mvBal`) and, in a saved month, says to change the box
  if the bank already showed the move. Older moves saved with `fx` (the old "keep typed Left now" rule, `mvFix`/`salFix`) are still reversed
  that way on Remove.
- **Card spending · last 3 months** (`cardAvgPanel`, Month-end after the insights, before the Pro lock; owner, 19 Nov 2026): its own table,
  never part of the suggested plan. Per card the average `cardSpend` over up to 3 checked-in months that have ended (`cardAvgMonths`), the
  latest month, and the average not covered by the plan (`cardOver`: card spending − left unspent). Button `cardxApply`: a Monthly item
  `cardx` "Card spending not covered by the plan" for the next 12 months in a separate category "Extra spending" / "ใช้จ่ายเพิ่มเติม"
  (never named with card/credit/บัตร, so it counts as spending; group = a spending group), with Undo; pressing again updates it.
- Bank accounts filled from the check-in (Net worth, Cash & bank / Savings): `a.cats` = categories kept in that account;
  month-end balance = what they have left after the month-end check-in. Only checked-in months up to this month; a number
  the person types always wins (flag `cauto`). Linking first replaces only the latest checked-in month. An account with the
  same name as a category follows it automatically (`catsOf`); `a.catsOff` = the person switched it off.
- Cards and loans in Net worth = what's owed AFTER that month's payments (month end; this month = latest typed). A month not
  typed is estimated (`estOwed`, flag `auto`, shown est.): last month + interest + card spending − that month's payments; later
  est. months follow (`writeEst`). Pay-off plans start from the latest balance. `oweModelV2` re-estimated old data once (`config.oweV`).
- Month-end › Credit card payments has an optional "Owe now" column = the card's Net worth balance for that month,
  through the same `data-wa` input as the Net worth table (card found with `cardAccForCat`). Empty shows the estimate.
- Month-end › Credit card payments has a New spending box per card (`config.cardNew[m][acc]`, optional, typed from the card app,
  wins). Empty = worked out: owe now − owed last month + paid this month (`cardSpend`; 0% installment parts count only by their
  monthly payment; shown as the placeholder, or "optional" until there are two months of balances). The alert splits what's
  owed into old debt carried over + new spending. Month-end section titles are bold with a gradient bar (`#app[data-tab=monthend]`).
  Under it, `cardMinLines`: next month's card set-aside vs minimum payment (`cardMinCheck`, `minPct` default 10% per card +
  installments), interest note when not paid in full. Overspent = card spending − left unspent (`leftUnspent`, same as the story).
  The result sits at the top under the story as the "Overspending alert" / "Cards on track" card (`cardOverTop`, `.alertc`).
  Both show in To do this month. A category checked in at month end uses its actual cash out everywhere (`walletFlows`).
- **Import spending** (Month-end panel `spPanel`, owner 16 Nov 2026, Free: "make people feel planning is important"): an export from ANY
  money app (Money Lover, MeowJot, a bank) as .xlsx/.csv, read IN THE BROWSER (never sent to our server; reuses `impReadXlsx`/`impReadCsv`).
  Only Date + Amount (or Expense/Withdrawal) are needed, Category if there is one; header row found by name EN/TH (`SP_HEAD`, `spHeader`,
  first 30 rows). Negative = spent when the file has negatives; a Type column or Withdrawal/Deposit columns also work. Left out: money in,
  rows ticked "Exclude"/transfer type, balance fixes ("Adjust Balance", "Last statement balance": `SP_ADJ`). Dates day first unless the file
  needs month first (`spMonthFirst`); Buddhist years OK. Each spend goes to its budget month by the pay cycle (`budgetMonthOf`).
  Steps: 1 pick the month (chips show its dates + "brought in" / "checked in") → 2 where the money went (bars) + match each app category to a
  Money category, "Not spending" or "+ New category" (`spGuess` first guess; saved in `config.spMap`, lowercased names only) → 3 check the
  numbers: editable total per Money category + untick single spends → "Put into <month> check-in" writes `meDraft` (Left now = available −
  spent; savings Balance now; investments Invested; cards Paid) with Undo; nothing is saved until Save month-end.
  Repeat uploads (owner: people re-export everything): Save month-end stores `config.spDone[month] = {at, fps}` (short hashes of date|category|
  amount|#n via `spHash`) for the spends brought in. Next time that month: "already brought in on …, N new spends": Add only the new spends
  (keeps the person's own corrections; default) / Replace / Leave it (default when nothing is new). A month checked in by hand but never
  imported asks Add / Replace with no default. Spends from last time missing from the file (`gone`: changed or deleted in the app) get a
  warning that a changed spend shows as new, so Replace is safer. Tested by `node tests/spend-import.test.mjs` (made-up files only).
  Step `sp_import` (in flowlytix-support EXTRA_STEPS). **Pick from Google Drive** (owner, 16 Nov 2026: Money Lover only exports to Drive, as a Google Sheet): Google Picker (`spDrive`,
  `pkLoad` loads apis.google.com/js/api.js) with the same drive.file permission: the person picks ONE file and only that file becomes
  readable (`PICK_APP` = Cloud project number 963989611279, the start of GD_CLIENT). A Google Sheet is fetched as .xlsx through Drive
  export, other files with alt=media (`spDriveRead` → `spRead`, same reader as upload). The button shows only when signed in (not the
  sample) and Settings › `PICKER_KEY` is set (`GET /api/picker` → {key}; a browser API key restricted to money.flowlytix.co + Picker API;
  not a secret, but set in Cloudflare, never in code). CSP (in BOTH `_headers`, which the live pages use, and worker/headers.js; a test checks they match): script apis.google.com,
  frame docs.google.com + drive.google.com, connect content.googleapis.com. Picking a card category shows a warning (`.sp-dw`): it fills
  the card's Paid (payments to the bank); purchases on the card belong in a spending category. Dropdown options carry value = the real
  category name (the Thai screen translates the visible text). Without the key: upload only + a hint to download the Google Sheet as .xlsx. Trust card / `TRUST()` / /pro
  `.trust` now say "…and any file you pick to import" (keep every line true).
- **Month-end step by step** (owner, 19 Nov 2026; `meStepApply` after every render, `meStepGo`): the SAME `#meForm` and boxes (saving
  unchanged), split into `.me-st` steps: 1 "What's left in each category?" (categories), 2 Savings & investments, 3 Credit cards, 4 Salary
  account + Save; steps without boxes are skipped. Dots on top (done ✓), Back / "Next: <step>" at the bottom, typed boxes kept between
  steps. On by default on phones (≤760px), off on computers; "Show as one table" / "Step by step" per device (`bp_mesteps`); a guided tour
  always shows the whole table. Above the check-in, Import spending and Move money are two small buttons (`meActs`; owner, 19 Nov 2026: "shrink the panels"): a panel opens only when tapped (`spOpen`, `moveOpen`); recorded moves still show as a short list with Remove (then the button sits in that panel); in step mode the long intro hint (`.me-intro`) is hidden (`body.me-stepmode`). On a phone in steps, every table (`.me-cards`, `.me-sav`, `.me-inv`, `.me-debt`) becomes one card per row
  with labels from `ME_CARD_L` / `ME_CARD_LS` (set as `data-l`, shown with ::before) and full-width boxes.
- Thai translation never swallows a cell that holds an amount plus a small note (`.avail-bf` in the mixed-content skip list of `i18nRun`):
  before, "3,500" + "500 carried in…" became "ยกมา 3,500500".
- Month-end shows when it was last saved: pill "✓ Saved 1 Nov 2026, 14:32" by the title and a line above Credit card payments
  ("the Paid amounts below are in your plan" / "Not saved for <month> yet"), from `config.checkin[m]` (`meSavedAt`).
- Card pay-off plan "Owed now" follows the latest Net worth month (Month-end Owe now, typed or estimated). A balance typed in the plan
  (`payoff.debts[acc].bal`, or `.rev` for a split card) is stamped with the Net worth month it replaced (`balAt` / `revAt`); once a newer
  month exists the plan follows it again. Old typed balances without a stamp stay, flagged `stale` when they differ: a notice
  "Newer balances from your Month-end check-in / Net worth" + **Use the latest balances** (`poSync`, clears them, Undo), and the folded
  section opens itself (`foldSummary` alert). Under each box: "typed by you" / "from Nov-26" (`poSrc`).
- Card pay-off plan (`simulatePayoff`): a split part at 0% with a monthly installment is paid exactly that installment until it ends and
  never gets extra money (owner, 16 Nov 2026: 54,000 at 5,400/month must take 10 months); spare budget goes to the other debts. A 0% part with no
  installment typed is treated like any debt. A part's typed balance (`bal`, stamped `asOf` = this month) is what's owed
  when typed: payments already recorded that month (`paidAt`, saved when typing) are in it, so `partBal` only takes off later payments
  (and a payment for that month lowered after typing never raises the typed balance: max(0, paid − paidAt); owner, 21 Dec 2026)
  (owner, 17 Dec 2026: 33,322 typed after paying 5,000 lost the 5,000 again, and the minimum check showed a ฿5,061 "not in an installment" part).
  The minimum line reads "installment ฿X + 10% of the ฿Y not in an installment".
- **+ Add a card** (Credit cards page, top right and in the Card pay-off plan header; owner, 26 Dec 2026: "how can I add a new credit card?"):
  form `cardAddForm` (card name, owe now for this month, "Paid from category": a new category with the card's name in the card group, or an
  existing one, unlinked card categories first) → the Credit card account, its balance in Net worth for `nowM` (`writeEst` for later months)
  and `payoff.map[acc] = category`, with Undo. Same result as Net worth › Add account (type Credit card) + Plan category. Opening it unfolds
  the Card pay-off plan section.
- What was paid on a card (`accPaid` = `accPaidDP` + `accPaidPC`): `config.debtPays[m]` for the card and its split parts that still exist,
  plus Credit cards › Pay card records (`config.cardPays`). A payment stored for a part that was removed later is ignored (owner, 19 Nov
  2026: Nov paid 5,000 counted as 10,000 after the KTC installment part was set up again), and removing a part (`poPartDel`) moves its
  recorded payments onto the card itself. The New spending hover shows "paid" split into here + Pay card when both exist.
- Credit cards › "Add N selected payments to Plan" (`poToPlan`) writes one Monthly plan item per ticked debt (`po<id>`, the pay-off
  schedule as set-asides until it's paid off); running it again updates the same items. It always says what it did in a message with
  **Undo**: per debt "added" / "old → new a month" / "same amount, dates updated" + the months; if the budget can't pay the debt off it
  says so instead of doing nothing.
- Suggested plan for next month (Month-end, `suggestFor`, Apply = `meApply`): average of the last 3 checked-in months that have
  ended and had money out (a running month or ฿0 is left out). Cards and loans (`isPayCat`: card category, or name/group with
  loan/mortgage/ผ่อน…, or a loan account of the same name) are never suggested below the plan ("kept").
- **Dashboard top** (`dashGlance`, right under the greeting, before To do): "Take-home · <month>" with a bar and four parts that add up
  to take-home (`dashSplit`: Spending & bills = allocAll − card/loan (`isPayCat`) − Saving groups; Card & loan payments; Saving & investing;
  No job yet, or "Over your take-home" in red), each a tap to its page; Net worth card (change vs last month, 6-month spark, own − owe).
  **Money health check** (`dashHealth`, inside the Needs attention box): no score (never an unexplained score), each line has the
  person's numbers + a button: plan fits take-home; debt payments ÷ gross (`afDebtNow`, ≤40% ok, ≤50% warn, else red); emergency fund months
  (`isEmergencyCat` balance ÷ `afSpend`, ≥6 ok, 3–6 warn, <3 red, none = warn); card balance still owed (`cardOwedAt`, 16% interest note).
  "Rules of thumb, not financial advice." Brand colours only (blue #1A7AFF spending, purple #5B3FD6 debt, teal #00C2A8 saving).
  Analytics: dash_split_tap {part}, dash_health_tap {status,to}, month_end_saved {first}.
- **Money Health Score out of 10** (`healthScore`, `healthCard` on Home under `dashGlance`; owner 15 Nov 2026; free; "คะแนนสุขภาพการเงิน"):
  the SAME 5 areas as the Money Check, 2 / 1 / 0 points each: Yearly bills (`billsAhead(12).probs`: none = 2, first shortfall beyond
  this month + 2 = 1), Payday plan (`dashSplit`: over take-home 0, more than max(฿500, 5%) with no job 1), Looking back (check-ins of the
  last 2 active months), Cards & loans (debt ÷ gross ≤ 40% = 1 + cards paid in full = 1), Safety (emergency fund ≥ 6 months 2, ≥ 3 = 1).
  Every area says why + one step + a button. No score until 3 areas are known (then scaled to 10, "Based on N of 5 areas").
  `config.hscore[month]` keeps just the number (24 months, not in the sample) for "▲ 1 since Oct". Label: Excellent / Good / Fair /
  Needs work / Getting started. "A guide to good money habits, not financial advice." The Money health check inside Needs attention stays.
  /check shows the score next to the money style (`hsc`): area points = answers ÷ 2, capped by the area's status (bad ≤ ½, watch ≤ 1½),
  score = the sum rounded; shared text includes it; check_complete sends {style, score}.
- **How your money is changing** (`cmpCard`, owner 2 Nov 2026, free): one card with a switcher Month · 3 months · Quarter · Year (`cmpV`,
  remembered per device `bp_cmpv`). Only checked-in months count (`cmpMonths`). Each month (`cmpMonth`): take-home, everyday spending
  (day-to-day categories less the yearly / one-off bills that fell due), big bills (those), card & loan payments (`isPayCat`), kept
  (take-home − all cash out − `salUsed`, same as Overview's Money kept) and % of take-home kept; saving categories aren't spending.
  Month = X vs X−1; 3 months = X vs the average of the checked months among the 3 before (needs 2); Quarter / Year = paired months
  (m vs m−3 / m−12) where both were checked in, so a running quarter or year compares the same months. No pair = it shows what there is
  plus a note on what to check in. Top changes: ≥ ฿300 and 10% (`cmpBig`), or rising 2+ times in a row (`cmpRising`, always listed first);
  one next step with Open Plan; every category with a 6-month line (`cmpSpark`, scaled to its own range). Calm colours (amber up, green
  down, never red). On Overview (top, full), Dashboard (compact, before Bills ahead) and Month-end (under the story, once that month
  is saved). The sample has 4 checked-in months (food rising, transport easing) so the card shows its story.
- Kept after card bills (Overview row under Cumulative kept, and a Month-end KPI next to Total money you have): cumulative
  kept − what's still owed on cards (`cardDebtAt`/`cardOwedAt`: Net worth balance up to this month WITHOUT 0% installment parts,
  which count only by their monthly payment; later months: − the plan's card payments less the installment part, never below 0;
  usual card spending (`cardSpendAvg`, average of up to 3 recent checked-in months) is added ONLY when the person switches it on
  (`config.cardFc === true`, "Count my usual card spending"; owner, 21 Dec 2026: it added ฿31,764.73 a month the plan doesn't have). The
  installment left is shown as a note. Shown only when a card has a balance. Cumulative kept itself = Total money you have (cash basis).
- Overview monthly table, per category: set aside, ↳ spent, ↳ moved in / out (`moveRow`, any category, only when there is a
  move), ↳ balance (`balRow`, only build-up categories `isBuildCat`: Saving/Investment groups, keep, sinking/emergency, goals,
  non-monthly items; hidden when always 0; bold = checked in, grey = plan).
  "Show details / Hide details" button above the table hides all ↳ lines (`ovDetail`, `bp_ovdet` per device, on by default).
- **A new amount starts in** (item editor, next to "Amount per payment"; owner, 17 Dec 2026: "I revise my 2027 plan but it also affects
  2026"): a changed amount applies from one month on, by default the month being viewed (`amtFromOf`, box `data-amtfrom`); months before it
  that followed the old amount get the old Cash out written in as their own number (`amtKeep`, overrides; `amtOrig` = the amount before
  this edit, reset on change). Set-asides were never touched by the amount. Month-end can't be saved for a month that hasn't started
  (toast), and empty saves for future months are dropped in `normalize`.
- New monthly items (+ Add item, quick-add) start in the month being planned (`newItemFrom`: `selMonth`/`nowM` when after the
  budget start → `it.due`), so they never put Cash out into months that are over. Clearing a Cash out box = back to automatic; 0 = none.
- Bills ahead (Plan top + Dashboard): next 12 months of all Cash out vs what each category will have set aside; one note
  each time a category's shortfall starts or grows, with how much more to set aside a month. Free sees this month + 2.
- Goals (Dashboard + Plan, `goalsCard`): a goal is a plan item with `goal:true`, One-off, amount = target, due = by when
  (+ New goal → quick-add `goal`: new category in the Saving group or an existing one; `goalSpread` spreads the set-aside evenly
  from `goalStart()` to the due month). Progress = the item's balance so far (`goalStats`); Behind → "Fix my plan" re-spreads.
  Item editor has "Show in Goals" for One-off items. "Can I afford it?" from a goal passes `goalId` so `afHave` counts the goal's
  own money before payout; goal categories aren't default afford wallets. Free 2 goals (`GOAL_FREE`), Pro `goals_unlimited`.
  **Special occasions** (owner, 2 Nov 2026): the New goal form offers a shared category (`__occ` → `occCat()`, Saving group, `w.shared`,
  or any category named Special occasions / โอกาสพิเศษ, `isShared`) for small one-off goals (party, gift, festival); it never retires.
  **Finished goals retire**: a category holding only goals (`goalCatEnd` = last due month) is hidden after that month once it holds no
  money and nothing flows (`catRetired(n,m)` / `catQuiet`): from Month-end lists, the Plan table (unless searched), category pickers
  (`liveNames`, moves). Overview, Category balances and Goals › Achieved keep the history. A leftover or overspend shows once on Month-end
  from the goal month's check-in (`goalLeftPanel`): Move ฿X to / Cover ฿X from (`addMove`, same as Move money), or Leave it there
  (`w.leftOk`). Setup › Categories: Hide (`w.hide=true`, still waits until the category is empty) / Show again (`w.hide=false`, never auto-hides).
- Where your money goes (Plan + Dashboard, `allocCard`): each group's plan set-aside as % of take-home; optional guideline
  `config.allocRule` (`ALLOC_RULES`: jars6 55/10/10/10/10/5, r503020) matched per CATEGORY (`allocCatBucket`: `config.allocMap[rule]["c:"+name]`, else a
  keyword guess from the category name (`allocGuessKw`: shop/travel → wants/play, saving → save…), else the old group choice, else
  `allocGuess` from the group), so "Shopping" in a "Living" group counts as a want; "Match your categories to the guideline". PVD (taken from the payslip before take-home) is its own row and counts as saving (jars: Financial freedom;
  50/30/20: Saving), base = take-home + PVD; `config.allocPvd=false` shows % without it. Saving & investing is shown with and
  without PVD. Free. Rule of thumb, not advice.
- Can I afford it? (tab `afford`, `renderAfford`, settings in `config.afford`): a big purchase checked against the plan.
  The person picks the categories that hold money for it (`a.wallets`; default Saving group / build-up categories, never
  Emergency fund; optional money with no job yet). Checks: cash by the month, monthly fit (median of up to 3 planned months),
  debt payments ÷ gross income (banks often 40–50%), emergency cushion (3+ months), true cost; verdict, suggestions,
  side by side, Add to my plan. Free: verdict + cash check; Pro (`afford_full`): the rest. Estimates, not advice.
  Smaller buys (owner, 18 Nov 2026: phone, MacBook): presets Phone ฿35,000 / Laptop ฿40,000 (0% for 10 months) / Gadget. Ways to pay
  (`a.mode`): cash, `inst0` card 0% installment (`a.n` months of `AF_NS`), `instr` card installment with interest (`a.mrate` % a month, flat
  on the price, default 0.8), `revolve` on the card paying `a.cpay` a month at `a.crate` % a year (default 16; `afRev`: months + interest,
  "never paid off" when the payment doesn't cover the interest), loan. Card ways need nothing upfront; the installment counts in the monthly
  fit and the bank check. Investments from Net worth (`afInvAccs`: Investments / Stocks / Crypto / Gold, never retirement or names with
  PVD/RMF/SSF/ESG) can be ticked (`a.accts`) and count at today's value, with a note on growth given up and selling time. Without a loan,
  Side by side compares ways to pay (pay now, 0%, card installment, on the card, sell investments, wait 3 months) with upfront, each
  month, true cost and verdict. Add to my plan for card ways = a Monthly item in the credit card category for the months, plus a reminder
  to add it on Credit cards › + Split.
- Sections fold: tap a section title (`foldSections`). `FOLD_START` = folded at first, `FOLD_NEVER` = a page's main
  table, never folded. A folded section shows its key number or warning (`foldSummary`); a warning opens it. Choices are
  remembered per device (`bp_fold`). Tours unfold everything.
- "This month" (`nowM`) = the budget month today falls in (`syncNow()` → `budgetMonthOf(today)`, run on every load and render), so
  with a pay cycle on the 25th (months named by their end) Nov starts on 25 Oct. Fund month-end NAVs use the period end (`periodOf(m).to`).
  Month-end opens on last month while it isn't checked in (`meDue`). A month still running shows a "still running" note
  (`.me-early`, with a button to check in last month) and its card Paid boxes start empty (plan as placeholder), so saving early
  never records card payments that weren't made.
  Typed but unsaved Month-end boxes survive re-draws (Owe now, New spending, min % save at once): `meDraft`, restored in
  `render` by `meDraftRestore`, cleared for that month on Save month-end.
- Pay cycle: salary is paid after the month is worked (`cycle.paid` "same"), so the "Salary for a month is paid" choice only
  shows for anyone already on "advance". Months are always named by the month they end (`cycle.label` "end": paid 28 Oct → Nov-26);
  the "Name each budget month by" choice only shows for anyone already on "start". The note says it plainly: "Your Oct salary, paid around 25 Oct, is your money for
  Nov-26: 25 Oct – 24 Nov" (payslip goes in its own month in Salary & Tax; planned in the next budget month with day > 1).
- Salary & Tax month table: blue (`cur`) = the payslip that pays for this budget month (`payMonthFor(nowM)`, tag "for Nov-26" or
  "this month"); soft gold (`xpay`, tag "extra pay") = a month with back-pay, bonus or freelance income.
- Payslip lines (Salary & Tax actuals, quick-add payslip): "Bonus, OT & allowances" (`extra`, taxable); "Unpaid leave / late"
  (`leave`, lowers gross and taxable pay); "Other deductions" (`od`: company loan, cooperative, uniform…; lowers take-home only;
  usual amount `p.odM` in Step 1 is the forecast). `income(m).od` shows in Overview › Other deductions.
- Salary & Tax opens with numbered steps (`stepBadge`, gradient `.stepb`): Start here · Step 1 salary, PVD and pay cycle
  (`payCycleFields`, same settings as Setup) → Step 2 allowances told HR → Step 3 every payday, type the payslip.
- Guided tours: `TOURS` (main, monthend) + `PAGE_TOURS` (`p_<tab>`, from the ? menu). When a page gets a new section, add
  a tour step (selector + English) and its Thai in I18N_TH; How to use (`renderGuide`) lists every page and feature.
- "To do this month" (Dashboard, `monthTodo`): steps that tick themselves off (last month's check-in, payslip, plan the
  take-home, bills covered, this month's check-in and balances from 6 days before month end, plan next month). Other pages
  show the next step as one line (`todoBar`). Phones (≤760px): a bottom bar like Flowlytix Fit, icon + short name: Home · Plan ·
  Month-end · Tools (`TAB_CORE`, `TAB_MORE`; Tools replaced More + Net worth on 19 Nov 2026; the same `#tabs` nav restyled at the end of the CSS; work-only: Salary & Tax ·
  Work log · How to use · Setup · More). The ? help button is computer-only; on phones its items (page videos, page tour, main and
  month-end tours, feedback, support, legal) are a Help section in the More sheet (`helpGo`). Tour steps can have `titlePhone`/`bodyPhone`.
- **Friendly pictures** (owner, 2 Nov 2026: Money should feel friendly, not like a finance system): `MART` + `art(name, cls)` = our own
  flat drawings of objects (wallet, piggy, calendar, plant, payslip, clock, bag, chart, card, house, book, gear, umbrella, envelope,
  flag, jars; no people), on Fit's soft mint/sky tile in the brand colours, made fresh to match Fit's style. Used in: the page header
  (`pageHead`, `PAGE_HEAD`: name, one calm line, picture; Dashboard puts the wallet by its greeting; How to use keeps its own title),
  card titles (`artDecorate` after each render, by the ? tip key in `ART_TIP`; Dashboard cards + Bills ahead / Pocket plan / Goals /
  Where your money goes anywhere; Bills ahead with a shortfall shows the umbrella), To-do steps and the Next bar (`TODO_ART`,
  picture + status badge), warnings (`.alertc` uses the card picture instead of a pulsing red "!") and empty panels. Add a picture
  for any new page or card. Never draw the logo here.
- Survey: one Flowlytix-wide survey (`?product=money&from=<page>&plan=&lang=`). Products: money, fit (since 2 Nov 2026; its
  own question-5 choices; linked from Fit's Setup › Need help? and sample bar), support, website, other. Links in the app (? menu, sample banner,
  rating card, one-time ask after 2 check-ins or a trial that ended, and the sidebar buttons `sideHelp`: survey + support ticket,
  computer only) show only when `SURVEY_LIVE` is true. No money data.
- Reviews & rating: survey Q9 = optional review + name to show + consent. The owner approves or hides reviews on
  support.flowlytix.co/admin › Survey; only approved + consented ones are public (`/api/survey/public`, CORS open, name and text only). The public
  rating = average satisfaction of verified signed-in users (ticket from `/api/survey/ticket` in the app's survey links;
  owners don't count; latest answer per person), shown only from 10 ratings (`MIN_RATINGS`): app sidebar / Dashboard,
  /pro (Money only), and the flowlytix.co box in `docs/wordpress-reviews-widget.html` (`?product=all`: every product,
  each review labelled with its product).
- Work log (tab `work`, `renderWork`, free): `config.work = {set:{type month|day, amt, hours, cut, pay}, log:{date:{ot:{"1","1.5","2","3"}, lv, half,
  note}}, paid:{P}}`. A pay period is named by its payslip month P (paid on `pay`; OT period ends on `cut`, e.g. 16–15 paid 28 →
  `wkPeriod`). Hourly = salary ÷ 30 ÷ hours (or wage ÷ hours); expected OT = Σ hours × rate × hourly; unpaid/absent days × daily rate.
  "Check with your payslip": OT typed vs expected; leave vs Salary & Tax `actual.leave`; "Add expected OT…" writes `salary[y].fc[P].other`.
  Amounts in 2 decimals (`wkB`).
  **At a glance** (`wkGlance`, right under the period bar, above the calendar): 5 tiles, each a tap to its detail (`wkJump`): About in your
  account (net, same numbers as Expected pay via `wkExpCalc`; Pro tag for locked past periods), Payday in N days, OT pay (+ pace to period end),
  Days worked so far (+ leave, unpaid in red), Payslip check (`wkSlipState`: ✓ Matches / ⚠ ฿X less / Not checked). Phone: 2 columns.
  Holiday work (`wkHolNote`, day editor on a day off or public holiday, and the Pay settings hint), Thai LPA s.62–63: monthly salary = 1× extra
  (the day is already paid), daily wage day off = 2×, public holiday = 1× extra, OT past normal hours on any holiday = 3×. Never tell a
  monthly-salary worker 2×. Pay period summary shows the working (`.wk-how`: hours × hourly rate × OT rate, and how the hourly rate is made).
  Analytics (`wkEv`, never amounts/hours/dates, not from the sample; params door + plan): work_log_view (once a session), work_first_ot,
  work_first_shift (once per browser), work_payslip_checked {result match|less|more} (once per period), work_to_salary, work_try_full_money,
  work_glance_tap {tile}; and app-wide pro_upgrade_click {from: page} on every Pro button.
  Google Sheet tab "Work log" (`gdViews`, one row per logged day: date, day, payslip month `wkPOf`, shift, leave, OT hours per rate, OT pay,
  note), only once the person has logged something. Older Sheets get the tab added on save (`gdTabsFor`, checks the Sheet's tabs once a
  session); if adding fails, that tab is skipped, never the save. Entry: landing card `ldWork` → `bp_intent=work` → Welcome note → lands on Work log. Sample data has a few days.
  The line under the period bar (`.wk-flow`) says it plainly: "Nov payslip (paid 28 Nov) → Salary & Tax Nov row → planned in Dec-26"
  (`budgetMonthOf(payDate)`): the OT period (cut) only decides which payslip; the payslip month and budget month follow Money's pay cycle.
- Work log door **money.flowlytix.co/work** (worker serves index.html; `WORK_DOOR`): own landing (`gdGateWork`), sample opens on Work log,
  Welcome = a short Work log form (paid by month/day, salary or wage, OT period end, payday) → `config.workOnly=true`, `cycle.day` = payday.
  Work-only (`body.workonly`, `WORK_TABS`: Work log, Salary & Tax, How to use, Setup; no quick-add, no To-do bar, page tour instead of the
  main tour). Same data and Sheet as Money. "Try full Money" (`workFull`, upsell card on the Work log, Setup › Menu) switches it off and
  adds the starter categories if there are none; Setup › Menu switches back (`workOnly`). Nothing is deleted either way.
  "Work log" stays English in both languages (it's the name); English month names in the Work log are fine.
  Officially live (the owner removed the Beta tag on 30 Oct 2026).
  Sign-ups through /work are labelled: Meta pixel CompleteRegistration content_name "Flowlytix Work log" (else "Flowlytix Money"),
  GA4 sign_up {product: work_log | money}, and door=work in the sign-up log (support admin › Money sign-ups › Signed up through).
  Paid twice a month (`set.split`, `pay2`; e.g. 1–15 paid 20th, 16–end paid 5th next month): the period is the month worked P,
  `wkPeriod(P).rounds` = 2 rounds, both = P's pay. Each round has its own payslip box and "Add to Salary & Tax" (`wkToSal` data-r):
  `config.work.pushed[P][r]`, and fc[P] = the sum of rounds pushed (one month total). Cycle day = round 1 payday, so P is planned in
  `wkPlanM(P)` (P+1). The main Money app stays monthly; never add half-month budgets.
  Daily wage (`type day`): pay = (days worked on `set.days` (Mon=0, default Mon–Sat) + paid leave/public holidays `WK_PAIDLV`) × wage + OT
  (`wkSumR`); payslip boxes = OT on the slip (`config.work.paid`, like monthly) + optional wages line (`config.work.wage`) vs days × wage; pushing writes fc.sal, fc.other (OT), fc.sso (5%, max 875)
  and creates the Salary & Tax year if missing. Phone: quick OT 1.5× buttons (`wkQuick`), non-work days greyed (`.wk-d.off`).
  OT hours are typed like a timesheet (`wkHrs`): 2.3 = 2.30 = 2 h 30 min, 2.45 = 2 h 45 min, 2.4 = 2 h 40 min (one digit = tens of
  minutes, except .5 = half an hour, so 1.5 = 1 h 30 min); a live "= 2 h 30 min" shows under each box (`.wk-hm`);
  stored as decimal hours, shown back as 2.30 (`wkHD`) and 2:30 on the calendar (`wkHM`).
  Work days (`set.days`, chips in Pay settings, both pay types; default Mon–Fri monthly, Mon–Sat daily); other days greyed.
  Summary: one OT line (per-rate rows only with 2+ rates), then "Expected by <period end>" (`wkFc`): the MEDIAN OT 1.5× hours of the
  work days so far ("usually 2:30 h a day"; owner 14 Nov 2026: one day without OT shouldn't make it 2:23; median 0 = nothing projected)
  × work days left without leave/OT typed; holiday OT (1×, 2×, 3×) is never projected. Leave check: a Salary & Tax
  "Unpaid leave / late" amount with no unpaid days logged is an info note (late time isn't logged), never a red warning.
  Day status (`wkSt`): a shift the person picks (`log[d].sh` "day" | "night") wins over the usual work days; full-day leave or Day off
  (`lv:"off"`) = not worked, half-day leave = half. Shifts are always picked by hand (owner decision: rotations differ by company):
  day editor chips Day shift / Night shift / Day off, or "Select several days" (`wkPick`, `wkSel`) → apply to all; in bulk, days already
  off or on leave stay as they are (`wkSetDay(d,v,true)`).
  Picking Day shift is explicit (`sh:"day"`, "Day" badge on the calendar, like "Night"); an unmarked day is the usual work day or day
  off (no badge, no chip lit, "Not marked: a usual work day"), and Clear goes back to that.
  Allowances live inside Pay settings (`wkAlPanel` in `.wk-set`). The person's own list (`config.work.al`: name, amt, kind month | day | att, shift any | day | night, prorate, slip), because
  every company pays differently. month = fixed (optional less for unpaid days ÷30); day = each day worked on that shift; att = attendance
  bonus, lost with any unpaid leave/absence or the period's "late" tick (`config.work.late[P]`). slip=false = paid separately (counted in
  Expected pay, left out of the payslip check). `wkAllow(range,P)`.
  **Expected pay** card (`wkExpCard`, right under the calendar): salary (less unpaid days) or wages, each allowance with its count, OT so
  far + OT still to come (`wkFc` pace), before deductions, social security (typed from the payslip in `set.sso`, else 5% of salary after
  unpaid days, max ฿875, and it says the company may count more, e.g. housing), tax / PVD / other deductions from Salary & Tax, then
  "About this much in your account". Free for the current period and for an earlier period until its payday + 7 days (the LAST
  round's payday when paid twice a month; `wkFreeP`), so a 16–15 period paid on the 28th stays free after its cut-off; older periods are
  Pro (`work_history`, `lockCard`). Payslip check has
  optional boxes per allowance on the slip (`config.work.alslip[P][id]`, one-payslip periods only). "Add to Salary & Tax" adds the
  allowances to fc.other only on Pro (`pushed[P][r].al`; Free shows a muted line under the button: keep allowances in Salary & Tax).
  It sends the Work log's whole estimate and replaces the month's forecast straight away (owner, 31 Oct 2026: the Work log is
  worked out, Salary & Tax is a guess): `wkSalPlan(P,r)` → fc.sal = monthly salary less unpaid days (daily wage: wages of the rounds
  pushed), fc.other = OT (+ allowances on Pro), fc.sso = typed from the payslip, else 5% of salary (max ฿875), same as Expected pay.
  The Bonus row is never touched. The message lists each change ("Salary ฿19,882.50 → ฿10,800") with **Undo** (`toastMsg(text, undo)`
  restores fc[P] and pushed[P]); if the payslip for P is typed it says its numbers still count. The "✓ In Salary & Tax" pill =
  `wkSalSame` (the forecast already holds the plan). The OT and wages checks stay line by line. `wkFullLink`: Work log only → "See your whole pay… in Money"
  (`workFull`, with the trial days); full Money → Open Salary & Tax (`wkGoSal`).
- Video tutorials: `videos/<id>-en|th.mp4` + `.jpg`, listed in `VIDEOS` (How to use grid, and the ? menu on matching
  pages). Recorded from the sample data at 780×1560; re-record when those screens change (last: 19 Nov 2026, Home · Plan · Month-end ·
  Tools bar, Month-end steps, goals made on screen; captions sit above the bottom bar). The recorder (scratchpad vid/rec.cjs + scripts.cjs, rebuilt
  19 Nov 2026; the scratchpad is wiped between sessions) scripts each video with numbered captions and tap dots, frames joined with ffmpeg.
  Landscape intros (1280×720, captions + music, `VID_WIDE` = wide player): `0-intro` (main landing) and `7-work-log` (45 s, the
  /work landing's video button `ldVideo` data-id, How to use grid, ? menu on the Work log). Made from phone screenshots of the
  sample data in a stage page with scenes, recorded frame by frame and joined with ffmpeg; re-record when those screens change.
  Their opening and closing screens show the logo on a Mid Navy rounded tile (the stage background is navy; the logo's face
  would vanish on it). `0-intro` re-made 19 Nov 2026 (stage.html + stagerec.cjs, same music): opens with the landing's promise "No more
  surprise bills", 8 scenes (Bills ahead, Pocket plan, Plan, To do, Month-end, card alert, tax, Tools), ends on "Start free: plan my year in 2 minutes".
- Tax allowances (`ALLOW_PRESETS`, kinds): donations are worked out last (`donDed`): "Donation" (`don`, 1×) and "Donation ×2" (`don2`:
  education, sports, social development, public hospital) together up to 10% of income after expenses and all other allowances;
  political party donation (`party`) up to ฿10,000. Old "Donation" rows of kind `other` become `don` in `normalize`.
- After every redraw `render` puts focus back on the box being typed in, but on phones (`pointer: coarse`) never on a dropdown or a
  date/month box: focusing one there re-opens its list right after a pick (owner, 18 Nov 2026).
- Wide tables keep their sideways scroll across redraws and page switches (`scrollMem`, keyed by page + table header, not by
  position on the page); with nothing remembered a table opens on its current-month (`th.cur`) column (`scrollRestore`).
- Amounts everywhere (`fmt`, `baht`): whole baht as 1,234, anything with satang keeps 2 decimals (100.50, never rounded to 101).
  Amount boxes get thousand separators when drawn or left, never while typing (`fmtIn`, `SEP_SEL` = `input.num` / inputmode
  decimal, not type=number); every input is read with `num()`, which drops the commas. Never parse an amount box another way.
- Bilingual EN/TH. Static English text is translated by the `I18N_TH` dictionary (exact-string pairs, patterns
  `{฿} {n} {month}`); new dynamic text uses `L2(english, thai)`. Every new user-facing string needs Thai.
- Every section title gets a "?" tip: add an entry to `TIPS` (English + Thai).
- Must work on phones (390px wide, no sideways scrolling) and in dark mode.
- Brand: FLOWLYTIX (navy) + "Money" (blue→teal gradient); colours #1A7AFF, #00C2A8, #0D1B3E.
- **Logo (owner rule, every Flowlytix site and product): use ONLY `brand/flowlytix-logo.png`** (the infinity with a face and a
  sparkle, 1024 px, see-through background; also in the support and funds repos). Resize, crop or pad it; never draw, generate,
  recolour or "improve" a logo. Background: white or dark, whichever suits (owner); on dark the sparkle shows white, as it
  should. Use Mid Navy #1A2D5A, not #0D1B3E (the navy face disappears on it). `python3 tools/brand-icons.py icons app|favicon` makes
  every size: favicons (rounded Mid Navy square, inline 48 px data URI in index/pro/template/survey.html) and home-screen icons (Mid Navy).
  Bump `CACHE` in sw.js after changing icons.

## Tests (run before pushing)
- `node tests/worker.test.mjs` and `node tests/auth.test.mjs` — server logic with a simulated Google/Stripe; all must pass.
- `node tests/quickstart.test.mjs` — the quick start plan builder (monthly + yearly items, set-aside maths, assumed flag, no mixing).
- `node tests/ics.test.mjs` — the calendar file builder (time zone, repeats, folding of Thai text, escaping).
- `node tests/spend-import.test.mjs` — Month-end › Import spending's file reading (any app's export: headers, dates, signs, left-out rows).
- `node tests/import.test.mjs` — the template import's file reading (the block between the "template import: reading the file"
  markers in index.html) against the real template, `tests/fixtures/template-filled-libreoffice.xlsx` (re-saved by a spreadsheet app) and CSV.
- For app changes, also open the app with "Try it with sample data first" and check the changed pages in EN and TH,
  on desktop and at phone width.
