# Practitioner Tongue Review — Legal Pages Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

> **Revision 2026-12-27.** The pages changed after this plan: the "report ready" email has no attachment since backend `9a878d7` (2026-12-18), and review emails go through Resend, not Postmark. The page drafts quoted below are history; `privacy.html` and `consumer-health-privacy.html` are current. The publish placeholder is now `RESEND_RETENTION_DAYS`.

> **Revision 2026-12-03.** Updated for founder decisions dated 2026-12-01 to 2026-12-03 and checked against the backend branch at `567ef8b` (README "Practitioner review", `docs/how-to/practitioner-review-setup.md`, `internal/handlers/user.go` account deletion, `ReviewV1Repository.DeleteRequest`) and the store-policy report (`holisticMe-mobile-tcm-practitioner-review/docs/superpowers/reports/2026-11-30-practitioner-review-store-check.md`). What changed:
> - **Practitioner's role decided.** Alexis Popich (EAMP, Washington) is a service provider acting for HolisticMe, Inc. under a service agreement, not an independent recipient. Pages describe her that way and say we don't sell or share data with her (Tasks 1, 2, 4). Former counsel question C2 becomes "does the agreement meet the processor contract rules" (Task 7).
> - **Training copies are opt-in.** A separate, optional box, unchecked by default, asked on every review including follow-ups. A de-identified copy is made only for reviews where it was ticked. This replaces the disclosure-only design (spec D18 as written on 2026-11-30). The "No research use" paragraph now stays true as written, with the opt-in named (Tasks 1, 2, 3, 4, 7).
> - **Deletion as built.** Unpaid requests deleted after 7 days. In the app, a review can be deleted when it is unpaid, delivered, refunded or canceled; while it is paid, submitted, in review or reviewed the app says why it can't (backend answers 409 `review_in_progress`). Account deletion removes everything whatever the status: requests, answers, labels, reports, report PDFs, remembered health answers, tongue scan photos and waitlist sign-ups. Training copies already made under the opt-in, and practitioner access-log rows (no health data), are kept (Tasks 1, 2, 3).
> - **Refunds as built.** Automatic full refund if answers haven't reached us within 14 days of payment; any other refund is handled by hand through support (`reviewadmin refund` for a `paid` request, the Stripe dashboard after that). There is no practitioner decline step: if she thinks the user should see a healthcare provider she ticks "refer" with a reason and the report is still delivered. The old "at our discretion after she starts" default is gone (Task 4).
> - **Availability.** Washington State residents only, signed-in account, and on iPhone only in the US App Store. Payment is a Stripe Payment Link, Stripe acting as payment processor (Tasks 1, 4).
> - **Store decisions that touch these pages.** Google Play Health apps declaration is "Health and fitness", so pages must not describe the review as medical or telehealth. The Play listing may carry Google's required "not a medical device…" sentence as a store-only exception; that sentence never appears on these pages (Ground rules, Task 6).
> - **New disclosures found while checking the code:** the out-of-state "Notify me" waitlist (email + state, deleted with the account), the in-person "See Alexis" link in the report, and vendor copies kept by Stripe and Postmark (Tasks 1, 2, 4, 7).
> - **Copy rule tightened.** The terms' health-disclaimer bullet now quotes the report disclaimer verbatim instead of paraphrasing it, so the only uses of "diagnosis"/"treatment" on new text are the two verbatim sentences (Task 4).
> - **Training opt-in is built on the backend** (`d506706`): optional `trainingConsent` on create, stored per request with a timestamp, training copy made only when true, follow-ups carry their own value and never inherit it. The app's optional unchecked box is being added. Task 6 verifies the whole path on staging. The spec still reads D18 "no checkbox"; the founder decision overrides it.
> - **Counsel questions** renumbered and updated (Task 7). Still open: C1 MHMDA separate consents (flagged, may change consent boxes before launch), C2 processor agreement, C3 training opt-in and withdrawal, C4 de-identification, C5 disclaimers, C6 age, C7 refunds, C8 residency and storefront, C9 practitioner record retention, C10 access log kept after deletion, C11 vendor-held copies, C12 terms license for training copies, C13 in-person link, C14 English-only policies vs Chinese consent text.

**Goal:** Update the public legal pages for the paid practitioner tongue review: disclose what is collected, who sees it (the practitioner as our service provider), the optional de-identified training copy, Stripe and email handling, deletion and refunds; add a Washington My Health My Data Act (MHMDA) Consumer Health Data Privacy Policy page linked from the homepage. These pages must be **live before** any App Store / Play submission of the mobile build (spec §11).

**Architecture:** Static HTML in `holisticme-legal` (no build step). Edits to `privacy.html`, `data-privacy.html`, `terms.html`, `index.html`; one new page `consumer-health-privacy.html` that copies the existing page shell (header, styles, footer) from `privacy.html`.

**Tech Stack:** HTML + inline CSS, `python3 -m http.server` for local preview, Python's `html.parser` for a well-formedness check.

**Spec:** `holisticMe-mobile-tcm-practitioner-review/docs/superpowers/specs/2026-11-30-tcm-practitioner-review-design.md` (§3.6 consent text, §6–§8 data and privacy rules, §11–§14). The founder decisions in the revision note above override the spec where they differ (D18 training, deletion, refunds). Backend and mobile plans in the sibling worktrees describe exactly what is stored.

---

## Ground rules

- Work in `~/repo/holisticme-legal-tcm-practitioner-review` on `feat/tcm-practitioner-review` (branched from `main`). Never commit to `main`.
- **Not legal advice.** Every new or changed sentence goes to counsel before merge (Task 7). Do not merge or deploy until the founder confirms counsel signed off.
- The older branch `feat/review-pilot-privacy` (July 2026 pilot: voice notes, ≥6 scans, "no research use" for review data) is **superseded**; do not merge it. This plan starts from `main`.
- Describe only what the code does (backend README "Practitioner review", mobile plan Tasks 4, 7, 8). If an implementation detail changes, change the page. Task 6 verifies the training opt-in end to end on staging before publishing.
- **Copy rules (founder).** No "diagnose", "diagnosis", "treat", "treatment", "cure" or disease names on new or changed text, except the two verbatim disclaimer sentences: consent (b) and the report disclaimer (`ReportDisclaimer` in backend `review_copy.go`). Google Play's "not a medical device…" sentence belongs only in the Play listing, never on these pages. Plain English, no marketing words, none of the phrasing on the no-AI-slop list (for example "comprehensive", "robust", "seamless", "leverage", "Additionally", "Furthermore"). Keep each disclosure in one place and link to it.
- Pages describe the review as a constitution assessment and food guidance from a licensed practitioner, never as medical care or telehealth, to match the Play "Health and fitness" declaration.
- Set "Last updated" / "Effective" to the day the pages go live, in each page you change.

## What the pages must say (source of truth for every task)

| Fact | Where it comes from |
|---|---|
| Service available to Washington State residents only (self-attested); signed-in account required; on iPhone, offered only in the US App Store | spec §3.3, backend Create handler, founder 2026-12-01..03 (Apple storefront) |
| Collected for a review: chosen tongue photos (1–3), check-in answers (sleep, digestion, body signs, cycle if applicable, main concern, what changed for follow-ups), "about you" (birth date, sex, optional height/weight, usual day, optional job), pregnancy / trying to conceive / breastfeeding status, medicines and supplements, name and email for the report, profile items already in the app (constitution quiz, sex, allergies, tracked symptoms) | spec §3.5, mobile Task 7 payload |
| Out-of-state "Notify me": email and state stored to tell the user when the review reaches them; deleted with the account (matched by user id or account email) | spec D13, backend `review_waitlist`, `user.go` account deletion |
| Answers stay on the phone (encrypted) until payment succeeds; unpaid requests hold no health data on our servers | D19, mobile Task 8 |
| Pregnancy status, cycle status and medicines are remembered for the next review, used only by the review service | D7, `user_health_context` |
| Stored on Google Cloud (US); answers, health context and report text also encrypted by us (AES-256-GCM); photos and PDFs in a private bucket, shown through links that expire in minutes | spec §6, §8, backend README "Health data" |
| Who sees it: one licensed practitioner (Alexis Popich, EAMP, Washington) acting as **our service provider under a service agreement**, through a separate signed-in portal; every open, save, reveal and submit is logged. No sale or sharing of data to her | spec §4, access_log, founder 2026-12-01..03 |
| Payment: Stripe Payment Link opened in a browser sheet; Stripe acts as payment processor and gets the request reference and email only, never health data; we never see card details | D2, spec §8 |
| Email (Postmark): practitioner and founder emails contain no health data; reminder and refund emails contain no health data; the user gets "your report is ready" with their own report PDF attached | spec §8, setup guide Part 8 |
| Analytics: 9 funnel events with no properties; nothing from the check-in or report | spec §8 |
| Training copy: **only if the user ticks a separate optional box (unchecked by default), asked on every review including follow-ups.** On delivery, each usable photo not marked as showing the face is copied with a new random id, photo metadata removed, with the AI's reading and the practitioner's labels; no user/request/scan/device ids, answers, health context, report text or exact time (month only); used to measure and improve the tongue analysis; not re-identified; kept after account deletion | founder 2026-12-01..03 (replaces D18 disclosure-only), spec §6.7, backend `d506706` (`trainingConsent`, `training_consent_at`) |
| Deletion: unpaid requests deleted after 7 days; in the app a review can be deleted when unpaid, delivered, refunded or canceled, not while paid / submitted / in review / reviewed; account deletion removes all review requests, answers, labels, reports, report PDFs, remembered health answers, tongue scan photos and waitlist sign-ups whatever the status; paid but never sent → refunded at 14 days and the unsent draft cleared; access-log rows (ids, action, time; no health data) and training copies made under the opt-in remain | backend README "Deletion", `DeleteRequest`, `user.go`, founder 2026-12-01 |
| Refunds: automatic full refund if answers haven't reached us within 14 days of payment; any other refund by email to support@holisticme.app, done by hand (`reviewadmin refund` while `paid`, Stripe dashboard after). No practitioner decline: a "refer to a healthcare provider" flag still delivers the report | backend sweep, README "Support", setup guide Part 8 |
| Not medical care; consent (b) wording; report disclaimer | spec §3.6, backend `ReportDisclaimer` |

---

### Task 1: `privacy.html` — practitioner review disclosures

**Files:**
- Modify: `privacy.html`

- [ ] **Step 1: Summary box** — append one sentence to the end of the `<div class="highlight">` paragraph (before `</p>`):

```html
 If you buy a practitioner review (available to Washington State residents), the photos and answers you send are stored on our servers and seen by one licensed practitioner who works for us under a service agreement, and payment is handled by Stripe. If you tick the optional box on the consent screen, de-identified copies of your reviewed photos help us improve our tongue analysis (see Practitioner Review Service in Section 4 and our <a href="/consumer-health-privacy.html">Consumer Health Data Privacy Policy</a>).
```

- [ ] **Step 2: Section 2.1** — add after the "Chat History" `<li>`:

```html
      <li><strong>Practitioner Review (paid, Washington State residents):</strong> If you request a review by a licensed practitioner, we collect the tongue photos you choose (one to three), your answers to a short check-in (for example sleep, digestion, other body signs, menstrual cycle if it applies to you, and your main concern), basic details about you (birth date, sex, and optionally height, weight, a description of your usual day and your job), whether you are pregnant, trying to conceive or breastfeeding, the medicines or supplements you list, and the name and email address your report should go to. We also include items already in your GingerBee profile (your constitution quiz results, sex, allergies and tracked symptoms) so you aren't asked twice. Your answers stay on your phone, encrypted, until your payment goes through; only then are they sent to us. Reviews require a signed-in account.</li>
      <li><strong>Review waitlist:</strong> If you don't live in Washington State and tap "Notify me", we store the email address and state you enter so we can tell you when the review is available where you live.</li>
```

- [ ] **Step 3: Section 2.2** — append to the "Usage Data" `<li>` (before `</li>`):

```html
 For practitioner reviews, product analytics record only which step of the purchase you reached (for example "check-in started" or "report opened"), with no details of your answers, photos or report.
```

- [ ] **Step 4: Section 3** — add after the GingerBee chat bullet:

```html
      <li>Operate the paid practitioner review: send the photos and answers you submit to the licensed practitioner preparing your review for us, deliver your report in the app and by email, remind you if your answers didn't finish sending after payment, refund you automatically if they never do, and remember your pregnancy, cycle and medicine answers so the next review can be prefilled</li>
      <li>If you opt in for a review, make de-identified copies of the reviewed photos and the practitioner's notes on them to measure and improve the accuracy of our tongue analysis (see Practitioner Review Service in Section 4)</li>
```

- [ ] **Step 5: Section 4** — insert a new subsection after the "Chat Conversation Storage" block and before the "No research use" paragraph:

```html
    <h3>Practitioner Review Service</h3>
    <p>The practitioner review is a paid, one-time service for Washington State residents. A licensed East Asian Medicine Practitioner (EAMP) in Washington, working for HolisticMe, Inc. under a service agreement, reviews your tongue photos and answers and writes a report with food guidance. The review is a constitution assessment and food guidance; it is not medical care.</p>
    <ul>
      <li><strong>Before you pay:</strong> your answers and photo choices are kept only on your phone, encrypted. We create a request record with your consent choices and email, but no health information, so if you don't pay we hold none. Unpaid requests are deleted after 7 days.</li>
      <li><strong>After you pay:</strong> the app sends your answers and photo choices to us. We store them on Google Cloud in the United States. In addition to Google Cloud's own encryption, we encrypt your answers, your remembered pregnancy, cycle and medicine answers, and the report text with a key only our service holds. Photos and report files stay in a private storage bucket and are shown to you and the practitioner through links that expire within minutes.</li>
      <li><strong>Who sees it:</strong> one licensed practitioner, through a separate portal that requires a sign-in link sent to the practitioner's email. She acts for us as a service provider: she uses what you send only to prepare your review for us, under our service agreement. We do not sell your information to her or share it with her for any other purpose. She sees the photos and answers for requests sent to her, GingerBee's AI reading of those photos, and, for follow-up reviews, your previous report and photos. We keep a log of each time she opens, saves or submits a request. The log contains no health information.</li>
      <li><strong>Your report:</strong> stored on our servers so you can read it in the app, and emailed to you as a PDF. The practitioner's corrections are shown next to GingerBee's original reading on your scan; the original reading is kept unchanged.</li>
      <li><strong>Remembered answers:</strong> your pregnancy, trying-to-conceive or breastfeeding status, cycle status and medicines are saved to prefill your next review. Other GingerBee features (such as meal plans, food scans and chat) do not use them.</li>
      <li><strong>Payment:</strong> you pay through a Stripe payment page that opens inside the app. Stripe is our payment processor. It receives a reference number for your request and your email address, never your answers or photos. We never see or store your card details. Refunds are described in our <a href="/terms.html">Terms of Service</a>, Section 4.4.</li>
      <li><strong>Emails:</strong> sent through Postmark. Emails to the practitioner and to our team say only that a request exists, with a link; reminder and refund emails to you contain no health information. The email that tells you your report is ready attaches your own report.</li>
      <li><strong>Optional de-identified copies for improving our tongue analysis:</strong> on the consent screen of each review, including follow-ups, there is a separate box you can tick to let us keep de-identified copies. It is unchecked unless you tick it, and you can buy the review without it. If you tick it, when your report is delivered we make a separate copy of each reviewed photo that the practitioner marked as usable and that shows only the mouth area. The copy gets a new random identifier, the photo's metadata is removed, and it is stored with GingerBee's AI reading, the practitioner's notes on the tongue's appearance (such as color, coating and shape) and the month it was taken. It does not include your name, email, account or device identifier, request or scan identifiers, your answers, your remembered health answers, or your report. We use these copies only to measure and improve our tongue analysis. We do not try to re-identify them and will require the same of anyone we share them with. If you leave the box unchecked, no copy is made from that review. If you change your mind before your report is delivered, email us and we will not make the copy. Copies already made no longer identify you, so they are kept when you delete a review or your account.</li>
    </ul>
```

- [ ] **Step 6: Update the "No research use" paragraph** — replace it with:

```html
    <p><strong>No research use without your explicit consent.</strong> We do not use your tongue images or your GingerBee conversations for research or to train AI models beyond providing your own service, unless you opt in. The only such opt-in the app offers today is the optional box on the practitioner review consent screen, described above. Tongue photos you never send for a practitioner review, and reviews where you leave that box unchecked, are not copied.</p>
```

(Counsel question C3 covers whether this change needs advance notice to existing users under Section 9. Because the new use is opt-in only, the existing promise is kept.)

- [ ] **Step 7: Section 5** — replace the "Service Providers" `<li>` and add one item after it:

```html
      <li><strong>Service Providers:</strong> Cloud hosting (Google), payment processing (Apple/Google for in-app purchases; Stripe for practitioner reviews), transactional email delivery (Postmark), crash reporting (Firebase Crashlytics), product analytics (Amplitude), and, for practitioner reviews, the licensed practitioner who prepares your review. Service providers act for us and may use your information only to provide their service to us.</li>
      <li><strong>Licensed Practitioner:</strong> If you buy a practitioner review, the licensed practitioner preparing it sees the photos and answers you send with that request, as described in Section 4. She works for HolisticMe, Inc. under a service agreement, and is named, with her license, before you pay. If you choose to visit her practice through the link in your report, that visit is between you and her practice.</li>
```

The existing first line of Section 5 ("We do not sell your personal data.") stays. Stripe's details (reference and email only, never answers or photos) are in Section 4; don't repeat them here.

- [ ] **Step 8: Section 7** — append to the second paragraph (before `</p>`):

```html
 Practitioner review requests and reports are kept so you can read your reports again. You can delete a review in the app (<strong>Profile &rarr; My practitioner reviews</strong>) when it is unpaid, delivered, refunded or canceled. While a paid review is with the practitioner, the app can't delete it; deleting your account removes it at any time. Deleting your account deletes all your review requests, answers, the practitioner's notes, reports and report files, your remembered pregnancy, cycle and medicine answers, your tongue scan photos, and any review waitlist sign-up. Unpaid requests are deleted after 7 days. We keep records of when the practitioner opened or worked on a request (these contain no health information) and any de-identified photo copies made with your opt-in, described in Section 4. Stripe keeps its own payment records under its own policies.
```

- [ ] **Step 9: Section 8** — add a sentence to Children's Privacy: `The practitioner review is offered only to adults.` (Counsel question C6 decides the age; the app's birth-date wheel currently allows ages 13+, see C6.)

- [ ] **Step 10: Washington link** — add to Section 6 (after the rights list):

```html
    <p><strong>Washington residents:</strong> see our <a href="/consumer-health-privacy.html">Consumer Health Data Privacy Policy</a> for your rights under the Washington My Health My Data Act.</p>
```

- [ ] **Step 11: Date** — set `<p class="last-updated">` to the publish date.

- [ ] **Step 12: Check and commit**

```bash
python3 - <<'EOF'
from html.parser import HTMLParser
class P(HTMLParser):
    def __init__(s): super().__init__(); s.stack=[]
    def handle_starttag(s,t,a):
        if t not in ('br','img','meta','link','input','hr'): s.stack.append(t)
    def handle_endtag(s,t):
        assert s.stack and s.stack[-1]==t, f"mismatched </{t}> (open: {s.stack[-3:]})"; s.stack.pop()
p=P(); p.feed(open('privacy.html',encoding='utf-8').read()); assert not p.stack, p.stack; print('privacy.html ok')
EOF
git add privacy.html
git commit -m "docs(privacy): disclose practitioner review data, practitioner as service provider, Stripe, opt-in training copies"
```

Expected: `privacy.html ok`.

---

### Task 2: New `consumer-health-privacy.html` (Washington MHMDA)

RCW 19.373.020 requires a separate Consumer Health Data Privacy Policy, linked prominently from the homepage, that states: categories of consumer health data collected and why; categories of sources; categories shared; third parties and affiliates it is shared with; and how to exercise rights. This page also covers the rights in RCW 19.373.040 (confirm and access, list of third parties, withdraw consent, delete) and an appeal path. The practitioner, Google Cloud, the AI analysis provider and Postmark are listed as processors acting for us (founder decision; counsel C2 confirms the agreements meet RCW 19.373.060).

**Files:**
- Create: `consumer-health-privacy.html`

- [ ] **Step 1: Copy the page shell**

```bash
python3 - <<'EOF'
src = open('privacy.html', encoding='utf-8').read()
head, _, rest = src.partition('<div class="container">')
head = head.replace('<title>Privacy Policy - GingerBee</title>', '<title>Consumer Health Data Privacy Policy - GingerBee</title>')
head = head.replace('<h1>Privacy Policy</h1>', '<h1>Consumer Health Data Privacy Policy</h1>')
open('consumer-health-privacy.html', 'w', encoding='utf-8').write(head + '<div class="container">\n<!-- BODY -->\n  </div>\n</body>\n</html>\n')
EOF
```

- [ ] **Step 2: Replace `<!-- BODY -->` with the policy**

```html
    <p class="last-updated">Effective: PUBLISH_DATE</p>

    <div class="highlight">
      <p><strong>Summary:</strong> This policy applies to consumer health data, as defined by the Washington My Health My Data Act, that HolisticMe, Inc. ("we") collects through the GingerBee app. It sits alongside our <a href="/privacy.html">Privacy Policy</a>. We do not sell consumer health data, and we do not share it with third parties or affiliates. The people and companies listed in Section 3 handle it only on our behalf.</p>
    </div>

    <h2>1. Consumer health data we collect, and why</h2>
    <table>
      <tr><th>Category</th><th>Examples</th><th>Why we collect it</th></tr>
      <tr><td>Tongue photos and their analysis</td><td>Photos you scan; AI reading of color, coating, shape and moisture</td><td>Show your results and history; for a practitioner review, let the practitioner read them; if you opt in for a review, make a de-identified copy (Section 3)</td></tr>
      <tr><td>Wellness and symptom information</td><td>Constitution quiz results, tracked symptoms, daily check-ins, allergies, cycle tracking you choose to enter</td><td>Personalize food guidance; sync to your account when signed in; include in a practitioner review you request</td></tr>
      <tr><td>Practitioner review check-in</td><td>Sleep, digestion, body signs, menstrual cycle, main concern, what changed since your last review</td><td>Prepare the review you paid for</td></tr>
      <tr><td>Reproductive and medicine information</td><td>Whether you are pregnant, trying to conceive or breastfeeding; medicines and supplements you list</td><td>Keep the practitioner's food guidance safe for you; prefill your next review</td></tr>
      <tr><td>Body measurements and birth date</td><td>Birth date, sex, optional height and weight</td><td>Prepare the review you paid for</td></tr>
      <tr><td>Practitioner report</td><td>The practitioner's notes on your photos, assessment, plan and recipes</td><td>Deliver the review to you in the app and by email; if you opt in for a review, include her notes on the tongue's appearance in the de-identified copy</td></tr>
      <tr><td>Inferences</td><td>GingerBee's AI tongue reading; the practitioner's constitution and pattern assessment</td><td>Show you results and food guidance</td></tr>
    </table>

    <h2>2. Where we get it</h2>
    <ul>
      <li>From you, in the app (photos, answers, profile).</li>
      <li>From our own analysis of your photos.</li>
      <li>From the licensed practitioner who prepares your review for us.</li>
    </ul>

    <h2>3. Who receives consumer health data</h2>
    <p>We do not sell consumer health data and do not share it with third parties or affiliates. The following receive it only to process it on our behalf, under contract, as our processors:</p>
    <table>
      <tr><th>Processor</th><th>What they receive</th><th>Why</th></tr>
      <tr><td>The licensed practitioner preparing your review (a Washington-licensed East Asian Medicine Practitioner, named in the app before you pay, working for us under a service agreement)</td><td>The photos and answers you send with that request, items from your profile listed in the check-in, GingerBee's AI reading of the photos, and your previous report and photos for follow-ups</td><td>Prepare your review for us. Sent only after you agree and your payment goes through.</td></tr>
      <tr><td>Google Cloud (hosting, United States)</td><td>All data we store, encrypted</td><td>Store and run the service</td></tr>
      <tr><td>Our AI analysis provider</td><td>Your tongue photo at scan time</td><td>Produce your tongue reading; not kept by the provider for its own use</td></tr>
      <tr><td>Postmark (email delivery)</td><td>Your email address and, for the "report ready" email, your own report PDF</td><td>Send you your report</td></tr>
    </table>
    <p>Stripe processes payment for reviews and receives your request reference and email address, not consumer health data. Amplitude receives product analytics that do not include consumer health data. We have no affiliates that receive consumer health data.</p>
    <p><strong>De-identified data, only with your opt-in.</strong> Each practitioner review has a separate, optional box, unchecked unless you tick it. If you tick it, when that review is delivered we keep a de-identified copy of each usable reviewed photo with the AI reading and the practitioner's notes on the tongue's appearance, as described in our <a href="/privacy.html">Privacy Policy</a>, Section 4. We take reasonable measures so it cannot be linked to you, we commit not to re-identify it, and we will contractually require anyone we share it with not to re-identify it.</p>

    <h2>4. Your consent</h2>
    <p>Before a practitioner review, the app asks for your consent to collect the photos and answers you send and to send them to the licensed practitioner, and asks you to confirm that the review is a constitution assessment and food guidance, not medical care. A third, optional box asks whether we may keep de-identified copies as described in Section 3; you can buy the review without it, and the app asks again on every review, including follow-ups. Your answers are not sent to us until your payment goes through.</p>
    <p>You can withdraw consent at any time by emailing us or deleting your account in the app. Once a review is delivered, refunded or canceled you can also delete it in the app; while a paid review is with the practitioner, the app can't delete that one review, but deleting your account removes it. Withdrawing does not undo a review already delivered, and we delete the data as described in Section 5. If you withdraw the optional consent before your report is delivered, we will not make the de-identified copy; copies already made no longer identify you and are kept.</p>

    <h2>5. Your rights</h2>
    <p>If you are a Washington resident (or your data is collected in Washington), you have the right to:</p>
    <ul>
      <li><strong>Confirm and access:</strong> ask whether we collect, share or sell your consumer health data, and get a copy of it, together with a list of all third parties and affiliates we shared it with and their contact details.</li>
      <li><strong>Withdraw consent</strong> to our collection and sharing.</li>
      <li><strong>Delete</strong> your consumer health data. In the app: <strong>Profile &rarr; My practitioner reviews &rarr; Delete</strong> for one review that is unpaid, delivered, refunded or canceled, or <strong>Profile &rarr; Data &amp; Privacy</strong> to delete your account and all associated data, including reviews in progress and stored report files and photos. We also tell our processors to delete it. Backups are purged within 90 days, as stated in our Privacy Policy. Unpaid review requests are deleted automatically after 7 days.</li>
    </ul>
    <p>To make a request, email <a href="mailto:privacy@holisticme.app?subject=Washington%20health%20data%20request">privacy@holisticme.app</a> from the email on your GingerBee account, or use the in-app options above. We respond within 45 days and may extend once by 45 more days when reasonably necessary, telling you why. We do not charge for up to two requests a year. We won't discriminate against you for using these rights.</p>
    <p><strong>Appeals.</strong> If we decline your request, you can appeal by replying to our decision or emailing <a href="mailto:privacy@holisticme.app?subject=Appeal%20of%20health%20data%20request">privacy@holisticme.app</a> with "Appeal" in the subject. We answer appeals within 45 days and explain our decision. If we deny your appeal, you can contact the Washington State Attorney General at <a href="https://www.atg.wa.gov/file-complaint">atg.wa.gov/file-complaint</a>.</p>

    <h2>6. Contact</h2>
    <p>HolisticMe, Inc. &middot; <a href="mailto:privacy@holisticme.app">privacy@holisticme.app</a> &middot; <a href="mailto:support@holisticme.app">support@holisticme.app</a></p>
```

Replace `PUBLISH_DATE` with the go-live date. If counsel's answer to C1 or C2 changes how the practitioner is classified, rewrite Section 3's lead sentence and the summary box together.

- [ ] **Step 3: Table styles** — add to the copied `<style>` block (the privacy shell has no table rules):

```css
    table { width: 100%; border-collapse: collapse; margin: 12px 0 20px; font-size: 15px; }
    th, td { text-align: left; vertical-align: top; padding: 10px 8px; border-bottom: 1px solid #E5E7EB; }
    th { color: var(--text-primary); font-weight: 600; }
    @media (max-width: 600px) { table { font-size: 14px; } th, td { padding: 8px 4px; } }
```

- [ ] **Step 4: Check and commit**

Run the Task 1 Step 12 parser on `consumer-health-privacy.html`, then:

```bash
grep -c "PUBLISH_DATE" consumer-health-privacy.html   # must print 0 after you set the date at publish time
git add consumer-health-privacy.html
git commit -m "docs: add Washington Consumer Health Data Privacy Policy"
```

(While the branch is in review, leaving `PUBLISH_DATE` is acceptable; Task 8 replaces it.)

---

### Task 3: `data-privacy.html` — export, delete, Washington link

**Files:**
- Modify: `data-privacy.html`

- [ ] **Step 1: Intro paragraph** — append: ` If you buy a practitioner review, the photos and answers you send are stored on our servers too (see below).`

- [ ] **Step 2: Export list** — add after the chat conversations `<li>`:

```html
        <li>Practitioner review requests, the answers you sent, your remembered pregnancy, cycle and medicine answers, and your reports</li>
```

- [ ] **Step 3: Delete card** — after the first `<ul>` (in-app deletion options) add:

```html
      <p>To delete a single practitioner review (your answers, the practitioner's notes and the report), open <strong>Profile &rarr; My practitioner reviews</strong>, tap the &hellip; button on the review and choose Delete. You can do this when a review is unpaid, delivered, refunded or canceled. While a paid review is with the practitioner, the app explains why it can't be deleted yet; deleting your account removes it at any time. Unpaid review requests are deleted automatically after 7 days.</p>
```

and add to the cloud-deletion `<ul>`:

```html
        <li>Permanently deletes your practitioner review requests, answers, the practitioner's notes, reports and report files, your remembered pregnancy, cycle and medicine answers, and any review waitlist sign-up, including reviews still in progress. De-identified photo copies you opted in to, described in our Privacy Policy, are not linked to you and are kept.</li>
```

- [ ] **Step 4: Washington section** — insert before `<h2>California Residents (CCPA)</h2>`:

```html
    <h2>Washington Residents (My Health My Data Act)</h2>
    <p>Washington residents have rights over their consumer health data, including access, a list of who we shared it with, withdrawing consent, and deletion. See our <a href="/consumer-health-privacy.html">Consumer Health Data Privacy Policy</a> for details and how to appeal a decision.</p>
```

- [ ] **Step 5: Date, check, commit**

Update `last-updated`, run the parser from Task 1 Step 12 on `data-privacy.html`, then:

```bash
git add data-privacy.html
git commit -m "docs(data-privacy): practitioner review export, deletion, Washington rights"
```

---

### Task 4: `terms.html` — practitioner review terms

**Files:**
- Modify: `terms.html`

- [ ] **Step 1: Section 2** — add a bullet: `<li>Paid reviews of your tongue photos by a licensed practitioner (Washington State residents only)</li>`

- [ ] **Step 2: New subsection 4.4** after 4.3 Refunds:

```html
    <h3>4.4 Practitioner Reviews</h3>
    <ul>
      <li><strong>What it is:</strong> a one-time review of your tongue photos and check-in answers by a Washington-licensed East Asian Medicine Practitioner who works for HolisticMe, Inc. under a service agreement and is named with her license before you pay. The report is a constitution assessment and food guidance. It is not medical care and does not create an ongoing practitioner relationship. If the practitioner thinks you should see a healthcare provider, your report says so and is still delivered.</li>
      <li><strong>Who can buy it:</strong> adults who live in Washington State and have a signed-in GingerBee account. On iPhone, the review is offered only in the United States App Store. By paying, you confirm you live in Washington State.</li>
      <li><strong>Price and payment:</strong> the price is shown in the app before you pay. Payment is a one-time charge processed by Stripe, our payment processor, through a payment page that opens in the app. It is not an App Store or Google Play purchase and does not renew.</li>
      <li><strong>Timing:</strong> we aim to deliver your report within the number of days shown in the app, counted from when your answers reach us.</li>
      <li><strong>Refunds:</strong> if your answers have not reached us within 14 days of payment, we refund you in full automatically. For any other refund request, email <a href="mailto:support@holisticme.app">support@holisticme.app</a>.</li>
      <li><strong>Your answers:</strong> you agree to answer accurately, including about pregnancy and medicines, because the practitioner relies on them to keep guidance safe for you.</li>
      <li><strong>Optional de-identified copies:</strong> if you tick the optional box on the consent screen for a review, you allow us to keep and use de-identified copies of that review's photos and the practitioner's notes on them to improve our tongue analysis, as described in our <a href="/privacy.html">Privacy Policy</a>, Section 4. Leaving it unchecked does not change your review.</li>
      <li><strong>Follow-ups:</strong> a follow-up review with the same practitioner is a separate one-time purchase at the price shown in the app, with the same terms. The optional box is asked again.</li>
      <li><strong>Seeing the practitioner in person:</strong> your report may include a link to the practitioner's own practice. A visit there is arranged and paid between you and her practice, under its own terms. We are not paid for referrals.</li>
    </ul>
```

(Refunds as built: the 14-day automatic refund in the sweep; everything else by hand through support. The earlier "at our discretion after she starts" default is removed. Counsel C7 reviews the result.)

- [ ] **Step 3: Section 7 Health Disclaimer** — add a bullet that quotes the report disclaimer verbatim (copy it from backend `review_copy.go` `ReportDisclaimer` at the time you edit; it must match character for character):

```html
      <li>Each practitioner report carries this notice: "This report is a constitution assessment and food guidance from a licensed practitioner. It is not a medical diagnosis or treatment. Consult a healthcare provider for medical concerns. If you are pregnant, trying to conceive, breastfeeding, or taking blood thinners, check with your doctor before changing your diet."</li>
```

(The verbatim report disclaimer is one of the two places "diagnosis" and "treatment" are allowed, D8. Don't paraphrase it.)

The existing highlight sentence at the top of Section 7 ("…should not be used to diagnose, treat, cure, or prevent any disease…") predates this plan. Leave it unchanged here; it's listed for the founder in Task 7.

- [ ] **Step 4: Date, check, commit**

Update `last-updated`, run the parser from Task 1 Step 12 on `terms.html`, then:

```bash
git add terms.html
git commit -m "docs(terms): practitioner review purchase, timing, refunds and optional training copies"
```

---

### Task 5: Homepage link (MHMDA "prominent link")

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add a link card** after the "Data & Privacy Choices" card:

```html
      <a href="/consumer-health-privacy.html" class="link-card">
        <h2>Consumer Health Data Privacy Policy</h2>
        <span>&rarr;</span>
      </a>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "docs: link the Consumer Health Data Privacy Policy from the homepage"
```

---

### Task 6: Local preview and consistency check

- [x] **Step 1: Serve and look at every changed page**

```bash
python3 -m http.server 8765
```

Open `http://localhost:8765/`, `/privacy.html`, `/consumer-health-privacy.html`, `/data-privacy.html`, `/terms.html` in a desktop width and a phone width (375 px). Check: the new homepage card, tables readable on a phone without sideways scrolling, every new link resolves.

- [ ] **Step 2: Cross-check against the implementation**

For each row of "What the pages must say", find the sentence on the pages that covers it and the code that makes it true (backend README / handler, mobile plan task). Any mismatch: fix the page or raise it with the founder. In particular:
- **Training opt-in, verify on staging** (backend `d506706`, withdrawal `618047f`; app checkbox `d8e4412`, latest choice sent on intake `f4e4db7`): the consent screen shows the optional box unchecked; a review with it unticked delivers with no `training_tongue_labels` row and no `training/` image; a review with it ticked stores `training_consent` + `training_consent_at` and gets a copy per usable, non-face photo; a follow-up shows the box unticked again and doesn't inherit the parent's choice.
- **Withdrawing the training opt-in before delivery** has a support path (a `reviewadmin` command or a documented step) so the promise in Privacy Section 4 and MHMDA Section 4 can be kept.
- **iPhone US-only**: the mobile build is limited to the US storefront or gates the review entry to it (store report decision 1).
- **Service agreement** with the practitioner is signed and says what Privacy Sections 4–5 say (use only for our reviews, confidentiality, no sale, deletion on our instruction).
- 7-day unpaid deletion and 14-day refund match the backend sweep (`POST /cron/review-sweep`).
- In-app delete blocked for `paid`, `submitted`, `in_review`, `reviewed` (409 `review_in_progress`), allowed for unpaid, `delivered`, `refunded`, `canceled`.
- Account deletion removes requests, labels, reports, PDFs, health context, tongue scans and waitlist rows (`internal/handlers/user.go`); access-log rows stay.
- "Answers not sent until payment" matches mobile Task 8 (`ReviewSubmitCoordinator`).
- The training copy excludes `face_visible` photos and keeps month only (`training_tongue_labels`).
- Postmark's message retention setting (setup guide Part 2) is known and fits "Postmark (email delivery)" in MHMDA Section 3; raise with the founder if report PDFs stay in Postmark's activity log for long.

**Checked 2026-12-03** against backend `5d07047` (feat/tcm-practitioner-review HEAD) and app `b27cef3` (feat/tcm-practitioner-review HEAD). Code checks that match the pages: consent version `2026-12-03b` and consent (a) "send them to a licensed practitioner who prepares the review for GingerBee"; create body carries no answers or scan ids, answers stay in the app's encrypted store until `paid`; 1–3 photos (`reviewMaxScans = 3`); answers, health context, assessment and draft snapshot sealed with AES-256-GCM; Stripe gets `client_reference_id` and `prefilled_email` only; 9 funnel events, no properties; sweep deletes unpaid at 7 days, refunds at 14 days; one-review delete removes request, labels, report and PDF only (not tongue scans or health context); account deletion as listed above, access log kept; access log covers `sign_in`, views, saves (reveal is inside `save_blind`), `submit_report` (no sign-out row); training copy only when `training_consent` is true, re-read after the delivered CAS, `reviewadmin training-off` refuses delivered requests; face-visible and unusable photos skipped, month only, image re-encoded; training box only on the consent and pay screen, new draft for follow-ups; review entry hidden on iOS outside the US storefront (fails closed); consent screen links `/privacy`, `/terms`, `/consumer-health-privacy` on `legal.holisticme.app` (Cloudflare serves extensionless paths; `/privacy` and `/terms` return 200 today). Pages at 375 px: no sideways scroll, tables fit. No page changes needed.

Still open (not checkable in code): staging E2E of the training opt-in; service agreement signed; Postmark retention (not in the setup guide; fills `POSTMARK_RETENTION_DAYS`); the app's birth-date wheel still allows 13+ while Terms 4.4 says 18 or older (C6).

- [x] **Step 3: Grep for leftovers and copy rules**

```bash
grep -n "PUBLISH_DATE\|POSTMARK_RETENTION_DAYS\|voice note\|Voice note\|six scans\|6 scans" *.html
grep -n -i -E "diagnos|treat|cure|medical device|telehealth" privacy.html consumer-health-privacy.html data-privacy.html terms.html
```

Expected: first grep shows only `PUBLISH_DATE` and `POSTMARK_RETENTION_DAYS` (until Task 8); the pilot's voice notes and ≥6 scans must not appear. Second grep shows only consent (b) or the verbatim report disclaimer in new text, plus the pre-existing terms Section 7 highlight sentence; "medical device" and "telehealth" must not appear at all.

---

### Task 7: Counsel packet (report to the founder; do not merge)

**Files:**
- Create: `docs/plans/2026-11-30-practitioner-review-counsel-questions.md`

- [x] **Step 1: Write the questions file** (written 2026-12-03; the file is the current version and supersedes the draft below, e.g. consent (a) is quoted at version `2026-12-03b`)

```markdown
# Practitioner review: questions for counsel

Pages to review (branch feat/tcm-practitioner-review): privacy.html, consumer-health-privacy.html (new),
data-privacy.html, terms.html, index.html. In-app consent texts: spec §3.6 and backend review_copy.go
(consents a and b, and the optional training box c).

Founder decisions already made (2026-12-01..03): the practitioner is our service provider under a service
agreement; training copies only with a separate optional opt-in per review; Play Health apps category
"Health and fitness"; iPhone review offered on the US App Store only, paid through a Stripe Payment Link;
deletion and refund rules as described in the pages.

C1. MHMDA separate consents (OPEN, may change the app before launch). RCW 19.373.030 requires consent
    to collect and a separate consent to share. Consent (a) is one checkbox: "I agree GingerBee may
    collect my photos and answers and share them with a licensed practitioner for review." Now that the
    practitioner is our processor, is one checkbox enough, or do we still need two (collect; share)?
    If two, the change is small (backend copy + one more checkbox) and must happen before launch.

C2. Processor agreement. Alexis Popich (EAMP, Washington) acts for HolisticMe, Inc. under a service
    agreement. Does that agreement need specific terms to make her a processor under RCW 19.373.060
    and a service provider under other state laws (use only on our instructions, confidentiality,
    deletion on request, help with consumer requests, no sale)? Is anything in her license duties
    inconsistent with that role?

C3. Training opt-in. The privacy policy has promised no AI training on tongue images without a separate
    opt-in. Each review now has an optional box, unchecked by default, asked again on follow-ups. Does
    that meet the promise and MHMDA consent for this use? Is advance notice to existing users needed
    (policy Section 9)? Is it acceptable that copies already made are kept after the user withdraws or
    deletes their account, because they are de-identified?

C4. De-identification. Does the training copy (new id, photo metadata removed, month only, no identifiers
    or free text, face photos excluded) meet MHMDA's de-identified data definition, given the public
    commitment not to re-identify and the contractual commitment we state for recipients?

C5. Consent (b) and disclaimers. Confirm the wording keeps the service outside the practice of medicine /
    East Asian medicine in a way that matters for liability, and that "licensed practitioner" + "food
    guidance, not medical care" is accurate given she is licensed and acting under her license.
    Also review the existing Terms disclaimers, which the founder decided to keep unchanged pending
    counsel: the top "Medical Disclaimer" box in terms.html ("not a substitute for professional medical
    advice, diagnosis, or treatment") and the Section 7 sentence listed for the founder below.

C6. Age. Should reviews be adults only (18+)? The app asks for birth date; we can block under-18 at that
    step if needed.

C7. Refund terms in terms.html 4.4 (automatic full refund at 14 days if answers never arrive; any other
    refund by email to support, decided by hand; no refund rule once the practitioner has started):
    acceptable under Washington consumer protection law? Do we need to state when we refuse a refund?

C8. Residency and storefront. Out-of-state users who travel to Washington, or Washington residents who
    move: anything we must do beyond the self-attestation "Do you currently live in Washington State?"
    Anything to say about Android users, where no storefront limit applies?

C9. Record retention. Does her license require client records to be kept for a period? If so, who keeps
    them (us, as her service-agreement counterparty, or her), and how does that fit with account
    deletion removing everything?

C10. Access log. Rows recording when the practitioner opened, saved or submitted a request (request id,
    action, time; no health data) are kept after the user deletes the review or account. Acceptable
    under MHMDA deletion, or should they be deleted or have the request id removed?

C11. Vendor copies. Stripe keeps payment records (email, amount) and Postmark may keep sent messages,
    including the report PDF, for its retention period. Does MHMDA deletion require us to delete those,
    and what should the pages say?

C12. Terms license. Terms 4.4 says ticking the optional box lets us keep and use de-identified copies.
    Is that enough, or do we need explicit license wording for the photos?

C13. In-person link. The report may link to the practitioner's own practice (no referral payment). With
    her acting as our service provider for reviews, can she use anything from a review if the user
    later books with her practice, and do we need to say so?

C14. Language. The privacy policy, Consumer Health Data Privacy Policy and terms are in English only,
    while the app shows the consent text in Chinese too (`review_copy.go` ZH strings). Is English-only
    acceptable for Washington users who read the consent in Chinese, or do the policies need a Chinese
    version, and which text controls if they differ?

For the founder (not counsel): terms.html Section 7 already says the app "should not be used to diagnose,
treat, cure, or prevent any disease". It predates this work and is not one of the two allowed verbatim
disclaimers. Keep, reword, or ask counsel?
```

- [x] **Step 2: Commit**

```bash
git add docs/plans/2026-11-30-practitioner-review-counsel-questions.md
git commit -m "docs: counsel questions for the practitioner review pages"
```

- [ ] **Step 3: Hand to the founder** with the branch name and the list of changed pages. Stop here until counsel answers; apply their edits as new commits.

---

### Task 8: Publish (after counsel sign-off, before app submission)

- [ ] **Step 1:** Confirm Task 6 Step 2 is fully ticked (training opt-in verified on staging, storefront limit in place, service agreement signed). Do not publish otherwise.
- [ ] **Step 2:** Replace `PUBLISH_DATE` and every "Last updated" date with the go-live date, and `POSTMARK_RETENTION_DAYS` (privacy.html Section 7, consumer-health-privacy.html Section 5) with the Postmark message retention period set in the Postmark account (setup guide Part 2); commit.
- [ ] **Step 3:** Open a PR to `main`; the founder merges after reading the final diff.
- [ ] **Step 4:** After the hosting deploy finishes, open `https://<legal host>/consumer-health-privacy.html` and `/privacy.html` and confirm the new text is live (the mobile plan's App Store / Play prerequisites check this).
- [ ] **Step 5:** Hand the founder the matching store answers so they say what the pages say: App Privacy and Play Data safety list health info, photos, email and purchase history; the practitioner is a service provider, so not "shared" in Play Data safety; training use is optional. Play Health apps declaration "Health and fitness". The Play listing's "not a medical device…" sentence stays in the listing only.
- [ ] **Step 6:** If counsel's answer to C1 is "two checkboxes", open follow-up changes in the backend (`review_copy.go`: consent texts) and mobile (consent screen + `createRequest` body) before the mobile release, and update MHMDA Section 4 to match.
