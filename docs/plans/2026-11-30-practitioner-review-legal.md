# Practitioner Tongue Review — Legal Pages Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Update the public legal pages for the paid practitioner tongue review: disclose what is collected, who sees it, the de-identified training copy (D18), Stripe and email handling, deletion and refunds; add a Washington My Health My Data Act (MHMDA) Consumer Health Data Privacy Policy page linked from the homepage. These pages must be **live before** any App Store / Play submission of the mobile build (spec §11).

**Architecture:** Static HTML in `holisticme-legal` (no build step). Edits to `privacy.html`, `data-privacy.html`, `terms.html`, `index.html`; one new page `consumer-health-privacy.html` that copies the existing page shell (header, styles, footer) from `privacy.html`.

**Tech Stack:** HTML + inline CSS, `python3 -m http.server` for local preview, Python's `html.parser` for a well-formedness check.

**Spec:** `holisticMe-mobile-tcm-practitioner-review/docs/superpowers/specs/2026-11-30-tcm-practitioner-review-design.md` (§3.6 consent text, §6–§8 data and privacy rules, §11–§14). Backend and mobile plans in the sibling worktrees describe exactly what is stored.

---

## Ground rules

- Work in `~/repo/holisticme-legal-tcm-practitioner-review` on `feat/tcm-practitioner-review` (branched from `main`). Never commit to `main`.
- **Not legal advice.** Every new or changed sentence goes to counsel before merge (Task 7). Do not merge or deploy until the founder confirms counsel signed off.
- The older branch `feat/review-pilot-privacy` (July 2026 pilot: voice notes, ≥6 scans, "no research use" for review data) is **superseded**; do not merge it. This plan starts from `main`.
- Describe only what the code does (backend plan Tasks 2–23, mobile plan Tasks 4, 7, 8). If an implementation detail changes, change the page.
- Plain language. No marketing words. Keep each disclosure in one place and link to it.
- Set "Last updated" / "Effective" to the day the pages go live, in each page you change.

## What the pages must say (source of truth for every task)

| Fact | Where it comes from |
|---|---|
| Service available to Washington State residents only; signed-in account required | spec §3.3, backend Create handler |
| Collected for a review: chosen tongue photos (1–3), check-in answers (sleep, digestion, body signs, cycle if applicable, main concern, what changed for follow-ups), "about you" (birth date, sex, optional height/weight, usual day, optional job), pregnancy / trying to conceive / breastfeeding status, medicines and supplements, name and email for the report, profile items already in the app (constitution quiz, sex, allergies, tracked symptoms) | spec §3.5, mobile Task 7 payload |
| Answers stay on the phone (encrypted) until payment succeeds; unpaid requests hold no health data on our servers | D19, mobile Task 8 |
| Pregnancy status, cycle status and medicines are remembered for the next review, used only by the review service | D7, `user_health_context` |
| Stored on Google Cloud (US); answers, health context and report text additionally encrypted by us (AES-256-GCM); photos in a private bucket, shown through links that expire in minutes | spec §6, §8 |
| Who sees it: the one licensed practitioner (Alexis Popich, EAMP, Washington) through a separate signed-in portal; every view is logged | spec §4, access_log |
| Payment: Stripe Payment Link opened in a browser sheet; Stripe gets the request reference and email only, never health data; we never see card details | D2, spec §8 |
| Email (Postmark): practitioner and founder emails contain no health data; the user gets "your report is ready" with their own report PDF attached | spec §8 |
| Analytics: 9 funnel events with no properties; nothing from the check-in or report | spec §8 |
| De-identified training copy: on delivery, each usable photo not marked as showing the face is copied with a new random id, photo metadata removed, with the AI's reading and the practitioner's labels; no user/request/scan/device ids, answers, health context, report text or exact time (month only); used to measure and improve the tongue analysis; not re-identified; kept after account deletion | D18, spec §6.7 |
| Deletion: user deletes one review in the app (My practitioner reviews → Delete); account deletion removes all review data and PDFs; unpaid requests deleted after 7 days; paid but never sent → refunded at 14 days and any answers deleted; access log rows and de-identified copies remain | spec §8, backend Tasks 17, 21 |
| Refund: automatic at 14 days if answers were never sent; other refund requests to support@holisticme.app | D19 |
| Not medical care; consent (b) wording; report disclaimer | spec §3.6, backend `ReportDisclaimer` |

---

### Task 1: `privacy.html` — practitioner review disclosures

**Files:**
- Modify: `privacy.html`

- [ ] **Step 1: Summary box** — append one sentence to the end of the `<div class="highlight">` paragraph (before `</p>`):

```html
 If you buy a practitioner review (available to Washington State residents), the photos and answers you send are stored on our servers and seen by one licensed practitioner, payment is handled by Stripe, and de-identified copies of reviewed photos help us improve our tongue analysis (see Practitioner Review Service in Section 4 and our <a href="/consumer-health-privacy.html">Consumer Health Data Privacy Policy</a>).
```

- [ ] **Step 2: Section 2.1** — add after the "Chat History" `<li>`:

```html
      <li><strong>Practitioner Review (paid, Washington State residents):</strong> If you request a review by a licensed practitioner, we collect the tongue photos you choose (one to three), your answers to a short check-in (for example sleep, digestion, other body signs, menstrual cycle if it applies to you, and your main concern), basic details about you (birth date, sex, and optionally height, weight, a description of your usual day and your job), whether you are pregnant, trying to conceive or breastfeeding, the medicines or supplements you list, and the name and email address your report should go to. We also include items already in your GingerBee profile (your constitution quiz results, sex, allergies and tracked symptoms) so you aren't asked twice. Your answers stay on your phone, encrypted, until your payment goes through; only then are they sent to us. Reviews require a signed-in account.</li>
```

- [ ] **Step 3: Section 2.2** — append to the "Usage Data" `<li>` (before `</li>`):

```html
 For practitioner reviews, product analytics record only which step of the purchase you reached (for example "check-in started" or "report opened"), with no details of your answers, photos or report.
```

- [ ] **Step 4: Section 3** — add after the GingerBee chat bullet:

```html
      <li>Operate the paid practitioner review: share the photos and answers you send with the licensed practitioner preparing your review, deliver your report in the app and by email, remind you if your answers didn't finish sending after payment, refund you automatically if they never do, and remember your pregnancy, cycle and medicine answers so the next review can be prefilled</li>
      <li>Measure and improve the accuracy of our tongue analysis using de-identified copies of reviewed photos and the practitioner's notes on them (see Practitioner Review Service in Section 4)</li>
```

- [ ] **Step 5: Section 4** — insert a new subsection after the "Chat Conversation Storage" block and before the "No research use" paragraph:

```html
    <h3>Practitioner Review Service</h3>
    <p>The practitioner review is a paid, one-time service for Washington State residents. A licensed East Asian Medicine Practitioner (EAMP) in Washington reviews your tongue photos and answers and writes a report with food guidance. The review is a constitution assessment and food guidance; it is not medical care.</p>
    <ul>
      <li><strong>Before you pay:</strong> your answers and photo choices are kept only on your phone, encrypted. We create a request record with your consent choices and email, but no health information, so if you don't pay we hold none. Unpaid requests are deleted after 7 days.</li>
      <li><strong>After you pay:</strong> the app sends your answers and photo choices to us. We store them on Google Cloud in the United States. In addition to Google Cloud's own encryption, we encrypt your answers, your remembered pregnancy, cycle and medicine answers, and the report text with a key only our service holds. Photos stay in a private storage bucket and are shown to you and the practitioner through links that expire within minutes.</li>
      <li><strong>Who sees it:</strong> one licensed practitioner, through a separate portal that requires a sign-in link sent to the practitioner's email. The practitioner sees the photos and answers for requests sent to them, GingerBee's AI reading of those photos, and, for follow-up reviews, your previous report. We keep a log of each time the practitioner opens, saves or submits a request. The log contains no health information.</li>
      <li><strong>Your report:</strong> stored on our servers so you can read it in the app, and emailed to you as a PDF. The practitioner's corrections are shown next to GingerBee's original reading on your scan; the original reading is kept unchanged.</li>
      <li><strong>Remembered answers:</strong> your pregnancy, trying-to-conceive or breastfeeding status, cycle status and medicines are saved to prefill your next review. Other GingerBee features (such as meal plans, food scans and chat) do not use them.</li>
      <li><strong>Payment:</strong> you pay through a Stripe payment page that opens inside the app. Stripe receives a reference number for your request and your email address, never your answers or photos. We never see or store your card details. If your answers never finish sending within 14 days of payment, we refund you automatically.</li>
      <li><strong>Emails:</strong> sent through Postmark. Emails to the practitioner and to our team say only that a request exists, with a link; they contain no health information. The email to you says your report is ready and attaches your own report.</li>
      <li><strong>De-identified copies for improving our tongue analysis:</strong> when your report is delivered, we make a separate copy of each reviewed photo that the practitioner marked as usable and that shows only the mouth area. The copy gets a new random identifier, the photo's metadata is removed, and it is stored with GingerBee's AI reading and the practitioner's notes on the tongue's appearance (such as color, coating and shape) and the month it was taken. It does not include your name, email, account or device identifier, request or scan identifiers, your answers, your remembered health answers, or your report. We use these copies only to measure and improve our tongue analysis. We do not try to re-identify them and will require the same of anyone we share them with. Because they no longer identify you, they are not deleted when you delete your account. This is described when you consent, before you pay.</li>
    </ul>
```

- [ ] **Step 6: Narrow the "No research use" paragraph** — replace it with:

```html
    <p><strong>No research use without your explicit consent.</strong> Apart from the de-identified copies of photos reviewed through the paid practitioner review described above, we do not use your tongue images or your GingerBee conversations for research or to train AI models beyond providing your own service. Any other such use would require a separate, explicit opt-in consent from you. Tongue photos taken before this change, and photos you never send for a practitioner review, are not copied.</p>
```

(Counsel question C3 covers whether this change needs advance notice to existing users under Section 9.)

- [ ] **Step 7: Section 5** — replace the "Service Providers" `<li>` and add two items after it:

```html
      <li><strong>Service Providers:</strong> Cloud hosting (Google), payment processing (Apple/Google for in-app purchases; Stripe for practitioner reviews), transactional email delivery (Postmark), crash reporting (Firebase Crashlytics), and product analytics (Amplitude)</li>
      <li><strong>Licensed Practitioner:</strong> If you buy a practitioner review, the licensed practitioner preparing it sees the photos and answers you send with that request, as described in Section 4. The practitioner is named, with their license, before you pay.</li>
      <li><strong>Stripe (practitioner review payments):</strong> Stripe receives your request reference and email address to process payment and refunds. Stripe does not receive your answers or photos. Stripe's own privacy policy covers your payment details.</li>
```

- [ ] **Step 8: Section 7** — append to the second paragraph (before `</p>`):

```html
 Practitioner review requests and reports are kept so you can read your reports again. You can delete a single review in the app (<strong>Profile &rarr; My practitioner reviews</strong>), and deleting your account deletes all your review requests, answers, remembered pregnancy, cycle and medicine answers, and report files. Records of when the practitioner opened your request, and de-identified photo copies described in Section 4, are kept.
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
git commit -m "docs(privacy): disclose practitioner review data, Stripe, de-identified training copies"
```

Expected: `privacy.html ok`.

---

### Task 2: New `consumer-health-privacy.html` (Washington MHMDA)

RCW 19.373.020 requires a separate Consumer Health Data Privacy Policy, linked prominently from the homepage, that states: categories of consumer health data collected and why; categories of sources; categories shared; third parties and affiliates it is shared with; and how to exercise rights. This page also covers the rights in RCW 19.373.040 (confirm and access, list of third parties, withdraw consent, delete) and an appeal path.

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
      <p><strong>Summary:</strong> This policy applies to consumer health data, as defined by the Washington My Health My Data Act, that HolisticMe, Inc. ("we") collects through the GingerBee app. It sits alongside our <a href="/privacy.html">Privacy Policy</a>. We do not sell consumer health data.</p>
    </div>

    <h2>1. Consumer health data we collect, and why</h2>
    <table>
      <tr><th>Category</th><th>Examples</th><th>Why we collect it</th></tr>
      <tr><td>Tongue photos and their analysis</td><td>Photos you scan; AI reading of color, coating, shape and moisture</td><td>Show your results and history; for a practitioner review, let the practitioner read them</td></tr>
      <tr><td>Wellness and symptom information</td><td>Constitution quiz results, tracked symptoms, daily check-ins, allergies, cycle tracking you choose to enter</td><td>Personalize food guidance; sync to your account when signed in; include in a practitioner review you request</td></tr>
      <tr><td>Practitioner review check-in</td><td>Sleep, digestion, body signs, menstrual cycle, main concern, what changed since your last review</td><td>Prepare the review you paid for</td></tr>
      <tr><td>Reproductive and medicine information</td><td>Whether you are pregnant, trying to conceive or breastfeeding; medicines and supplements you list</td><td>Keep the practitioner's food guidance safe for you; prefill your next review</td></tr>
      <tr><td>Body measurements and birth date</td><td>Birth date, sex, optional height and weight</td><td>Prepare the review you paid for</td></tr>
      <tr><td>Practitioner report</td><td>The practitioner's notes on your photos, assessment, plan and recipes</td><td>Deliver the review to you in the app and by email</td></tr>
      <tr><td>Inferences</td><td>GingerBee's AI tongue reading; the practitioner's constitution and pattern assessment</td><td>Show you results and food guidance</td></tr>
    </table>

    <h2>2. Where we get it</h2>
    <ul>
      <li>From you, in the app (photos, answers, profile).</li>
      <li>From our own analysis of your photos.</li>
      <li>From the licensed practitioner who prepares your review.</li>
    </ul>

    <h2>3. Consumer health data we share, and with whom</h2>
    <table>
      <tr><th>Recipient</th><th>What they receive</th><th>Why</th></tr>
      <tr><td>The licensed practitioner preparing your review (a Washington-licensed East Asian Medicine Practitioner, named in the app before you pay)</td><td>The photos and answers you send with that request, items from your profile listed in the check-in, GingerBee's AI reading of the photos, and your previous report for follow-ups</td><td>Prepare your review. Shared only after you agree and your payment goes through.</td></tr>
      <tr><td>Google Cloud (hosting, United States)</td><td>All data we store, encrypted</td><td>Store and run the service, as our processor</td></tr>
      <tr><td>Our AI analysis provider</td><td>Your tongue photo at scan time</td><td>Produce your tongue reading, as our processor; not kept by the provider for its own use</td></tr>
      <tr><td>Postmark (email delivery)</td><td>Your email address and, for the "report ready" email, your own report PDF</td><td>Send you your report, as our processor</td></tr>
    </table>
    <p>Stripe processes payment for reviews and receives your request reference and email address, not consumer health data. Amplitude receives product analytics that do not include consumer health data. We have no affiliates that receive consumer health data.</p>
    <p><strong>De-identified data.</strong> When a practitioner review is delivered, we keep a de-identified copy of each usable reviewed photo with the AI reading and the practitioner's notes on the tongue's appearance, as described in our <a href="/privacy.html">Privacy Policy</a>, Section 4. We take reasonable measures so it cannot be linked to you, we commit not to re-identify it, and we will contractually require anyone we share it with not to re-identify it.</p>

    <h2>4. Your consent</h2>
    <p>Before a practitioner review, the app asks for your consent to collect the photos and answers you send and to share them with the licensed practitioner, and asks you to confirm that the review is a constitution assessment and food guidance, not medical care. Your answers are not sent to us until your payment goes through. You can withdraw consent at any time by deleting the review in the app or emailing us; withdrawing does not undo a review already delivered, and we will delete the data as described in Section 5.</p>

    <h2>5. Your rights</h2>
    <p>If you are a Washington resident (or your data is collected in Washington), you have the right to:</p>
    <ul>
      <li><strong>Confirm and access:</strong> ask whether we collect, share or sell your consumer health data, and get a copy of it, together with a list of all third parties and affiliates we shared it with and their contact details.</li>
      <li><strong>Withdraw consent</strong> to our collection and sharing.</li>
      <li><strong>Delete</strong> your consumer health data. In the app: <strong>Profile &rarr; My practitioner reviews &rarr; Delete</strong> for one review, or <strong>Profile &rarr; Data &amp; Privacy</strong> to delete your account and all associated data. We also tell our processors to delete it. Backups are purged within 90 days, as stated in our Privacy Policy.</li>
    </ul>
    <p>To make a request, email <a href="mailto:privacy@holisticme.app?subject=Washington%20health%20data%20request">privacy@holisticme.app</a> from the email on your GingerBee account, or use the in-app options above. We respond within 45 days and may extend once by 45 more days when reasonably necessary, telling you why. We do not charge for up to two requests a year. We won't treat you differently for using these rights.</p>
    <p><strong>Appeals.</strong> If we decline your request, you can appeal by replying to our decision or emailing <a href="mailto:privacy@holisticme.app?subject=Appeal%20of%20health%20data%20request">privacy@holisticme.app</a> with "Appeal" in the subject. We answer appeals within 45 days and explain our decision. If we deny your appeal, you can contact the Washington State Attorney General at <a href="https://www.atg.wa.gov/file-complaint">atg.wa.gov/file-complaint</a>.</p>

    <h2>6. Contact</h2>
    <p>HolisticMe, Inc. &middot; <a href="mailto:privacy@holisticme.app">privacy@holisticme.app</a> &middot; <a href="mailto:support@holisticme.app">support@holisticme.app</a></p>
```

Replace `PUBLISH_DATE` with the go-live date.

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
      <p>To delete a single practitioner review (your answers and the report), open <strong>Profile &rarr; My practitioner reviews</strong>, tap the &hellip; button on the review and choose Delete.</p>
```

and add to the cloud-deletion `<ul>`:

```html
        <li>Permanently deletes your practitioner review requests, answers, remembered pregnancy, cycle and medicine answers, and report files. De-identified photo copies described in our Privacy Policy are not linked to you and are kept.</li>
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
      <li><strong>What it is:</strong> a one-time review of your tongue photos and check-in answers by a Washington-licensed East Asian Medicine Practitioner, who is named with their license before you pay. The report is a constitution assessment and food guidance. It is not medical care and does not create an ongoing practitioner relationship.</li>
      <li><strong>Who can buy it:</strong> adults who live in Washington State and have a signed-in GingerBee account. By paying, you confirm you live in Washington State.</li>
      <li><strong>Price and payment:</strong> the price is shown in the app before you pay. Payment is a one-time charge processed by Stripe through a payment page that opens in the app; it is not an App Store or Google Play purchase and does not renew.</li>
      <li><strong>Timing:</strong> we aim to deliver your report within the number of days shown in the app, counted from when your answers reach us.</li>
      <li><strong>Refunds:</strong> if your answers have not reached us within 14 days of payment, we refund you automatically. For any other refund request, email <a href="mailto:support@holisticme.app">support@holisticme.app</a> before your report is delivered; once the practitioner has started your review, refunds are at our discretion.</li>
      <li><strong>Your answers:</strong> you agree to answer accurately, including about pregnancy and medicines, because the practitioner relies on them to keep guidance safe for you.</li>
      <li><strong>Follow-ups:</strong> a follow-up review with the same practitioner is a separate one-time purchase at the price shown in the app.</li>
    </ul>
```

The refund rule after the practitioner has started ("at our discretion") is a **founder decision**, drafted here as a default; confirm or change it before counsel review.

- [ ] **Step 3: Section 7 Health Disclaimer** — add a bullet:

```html
      <li>Practitioner reviews are food and lifestyle guidance based on Traditional Chinese Medicine. They are not a medical diagnosis or treatment and do not replace seeing a healthcare provider. If you are pregnant, trying to conceive, breastfeeding, or taking blood thinners, check with your doctor before changing your diet.</li>
```

(This mirrors consent (b) and the report disclaimer, the only places the words "diagnosis" and "treatment" are allowed, D8.)

- [ ] **Step 4: Date, check, commit**

```bash
git add terms.html
git commit -m "docs(terms): practitioner review purchase, timing and refunds"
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

- [ ] **Step 1: Serve and look at every changed page**

```bash
python3 -m http.server 8765
```

Open `http://localhost:8765/`, `/privacy.html`, `/consumer-health-privacy.html`, `/data-privacy.html`, `/terms.html` in a desktop width and a phone width (375 px). Check: the new homepage card, tables readable on a phone without sideways scrolling, every new link resolves.

- [ ] **Step 2: Cross-check against the implementation**

For each row of "What the pages must say", find the sentence on the pages that covers it and the code that makes it true (backend plan task / mobile plan task). Any mismatch: fix the page or raise it with the founder. In particular:
- 7-day unpaid deletion and 14-day refund match the backend sweep (backend Task 17).
- "Answers not sent until payment" matches mobile Task 8 (`ReviewSubmitCoordinator`).
- The de-identified copy excludes `face_visible` photos and keeps month only (backend Task 16).
- Account deletion behavior matches backend Task 21.

- [ ] **Step 3: Grep for leftovers**

```bash
grep -n "PUBLISH_DATE\|voice note\|Voice note\|six scans\|6 scans" *.html
```

Expected: only `PUBLISH_DATE` (until Task 8). The pilot's voice notes and ≥6 scans must not appear.

---

### Task 7: Counsel packet (report to the founder; do not merge)

**Files:**
- Create: `docs/plans/2026-11-30-practitioner-review-counsel-questions.md`

- [ ] **Step 1: Write the questions file**

```markdown
# Practitioner review: questions for counsel

Pages to review (branch feat/tcm-practitioner-review): privacy.html, consumer-health-privacy.html (new),
data-privacy.html, terms.html, index.html. In-app consent texts: spec §3.6.

C1. MHMDA separate consents. RCW 19.373.030 requires consent to collect and a separate consent to share.
    The app's consent (a) is one checkbox: "I agree GingerBee may collect my photos and answers and share
    them with a licensed practitioner for review." Is one checkbox enough, or do we need two (collect; share)?
    If two, the change is small (backend copy + one more checkbox) and should happen before launch.

C2. Practitioner's role. Alexis Popich is an independent licensed EAMP paid per report. Is she our
    "processor" under MHMDA (needs a written contract limiting use to our instructions) or a third party
    receiving shared data? What should our agreement with her say (confidentiality, no other use, deletion,
    HIPAA status, her own record-keeping duties as a licensed practitioner)?

C3. Change to the "no research use" promise. The current policy says tongue images aren't used for AI
    training without a separate opt-in. The new text carves out de-identified copies of photos reviewed
    through the paid service, disclosed at consent. It applies only to reviews bought after the change.
    Is disclosure at consent enough, or do we need a separate opt-in or advance notice to existing users
    (policy Section 9 promises notice of significant changes)?

C4. De-identification. Does the training copy (new id, EXIF removed, month only, no identifiers or free
    text, face photos excluded) meet MHMDA's de-identified data definition, given the public commitment
    not to re-identify and the contractual commitment we state for recipients?

C5. Consent (b) and disclaimers. Confirm the wording keeps the service outside the practice of medicine /
    East Asian medicine in a way that matters for liability, and that "licensed practitioner" + "food
    guidance, not medical care" is accurate given she is licensed and acting under her license.

C6. Age. Should reviews be adults only (18+)? The app asks for birth date; we can block under-18 at that
    step if needed.

C7. Refund terms in terms.html 4.4 (automatic at 14 days; discretionary after review starts): acceptable
    under Washington consumer protection law?

C8. Out-of-state users who travel to Washington, or Washington residents who move: anything we must do
    beyond the self-attestation "Do you currently live in Washington State?"

C9. Record retention for the practitioner: does her license require her to keep client records for a
    period, and how does that interact with user deletion?
```

- [ ] **Step 2: Commit**

```bash
git add docs/plans/2026-11-30-practitioner-review-counsel-questions.md
git commit -m "docs: counsel questions for the practitioner review pages"
```

- [ ] **Step 3: Hand to the founder** with the branch name and the list of changed pages. Stop here until counsel answers; apply their edits as new commits.

---

### Task 8: Publish (after counsel sign-off, before app submission)

- [ ] **Step 1:** Replace `PUBLISH_DATE` and every "Last updated" date with the go-live date; commit.
- [ ] **Step 2:** Open a PR to `main`; the founder merges after reading the final diff.
- [ ] **Step 3:** After the hosting deploy finishes, open `https://<legal host>/consumer-health-privacy.html` and `/privacy.html` and confirm the new text is live (the mobile plan's App Store / Play prerequisites check this).
- [ ] **Step 4:** If counsel's answer to C1 is "two checkboxes", open follow-up changes in the backend (`review_copy.go`: consent texts) and mobile (consent screen + `createRequest` body) before the mobile release.
