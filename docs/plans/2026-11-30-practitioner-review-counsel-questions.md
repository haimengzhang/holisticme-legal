# Practitioner review: questions for counsel

Prepared 2026-12-03 for HolisticMe, Inc. This is not legal advice; it lists what we need counsel to decide
before the pages go live and the app is submitted.

## What to review

- Branch `feat/tcm-practitioner-review` of `holisticme-legal`. Changed pages: `privacy.html`,
  `consumer-health-privacy.html` (new, Washington My Health My Data Act policy), `data-privacy.html`,
  `terms.html`, `index.html` (homepage link to the new policy).
- In-app texts (backend `internal/services/review_copy.go`, consent version `2026-12-06b`; changed by
  the founder on 2026-12-06, see "Founder decisions already made"):
  - Statement (a), not a checkbox, shown under the title of the payment screen: "Your photos and
    answers go to Alexis as soon as payment goes through." Until 2026-12-06 this was a required
    checkbox: "I agree GingerBee may collect my photos and answers and send them to a licensed
    practitioner who prepares the review for GingerBee."
  - Consent (b), required checkbox, the only one Pay needs: "I understand this is a constitution
    assessment and food guidance, not a medical diagnosis or treatment, and does not replace seeing a
    healthcare provider."
  - Optional training box (c), unchecked by default, under the heading "Optional", app copy: "Help
    GingerBee improve tongue readings with your data". There is no further line about it on the
    screen. One link, "Terms and privacy", sits directly under the box.
  - Report disclaimer, printed on every report: "This report is a constitution assessment and food
    guidance from a licensed practitioner. It is not a medical diagnosis or treatment. Consult a
    healthcare provider for medical concerns. If you are pregnant, trying to conceive, breastfeeding,
    or taking blood thinners, check with your doctor before changing your diet."
  - Residency question before the check-in: "Do you currently live in Washington State?"
- The consent screen has one link, "Terms and privacy" (founder decision 2026-12-06; it had three). It
  opens the front page of the legal site, which lists the Privacy Policy, the Terms of Service, Data &
  Privacy Choices and the Washington policy. The app has no direct link to the Washington policy.
- Pages use two placeholders that we fill at publish: `PUBLISH_DATE` and `RESEND_RETENTION_DAYS`.
- Review emails go through Resend (backend `REVIEW_EMAIL_PROVIDER=resend`; staging since 2026-12-17). Production must be set the same way before the pages go live, or the pages must name Postmark again. Since backend `9a878d7` (2026-12-18) no review email carries an attachment or health data: the report is read in the app.

Checked against backend commit `5d07047` and app commit `b27cef3`. The pages describe what that code does.
The consent screen texts above were re-checked on 2026-12-06 against backend commit `a964a16` and app
commit `4ffc73b`, and the single link against the app commit that follows it.

## Founder decisions already made

| Date | Decision |
|---|---|
| 2026-11-30 | Follow-up review with the same practitioner is a separate one-time purchase. The report may link to her own practice ("See Alexis in person"); we take no referral payment. |
| 2026-12-01 to 2026-12-03 | Alexis Popich, EAMP (Washington), acts for HolisticMe, Inc. as a service provider under a service agreement. We do not sell or share data with her. |
| 2026-12-01 to 2026-12-03 | Washington State residents only (self-attested), signed-in account required. On iPhone, offered only in the US App Store; no storefront limit on Android. Payment through a Stripe Payment Link, Stripe acting as payment processor. |
| 2026-12-01 to 2026-12-03 | Google Play Health apps declaration "Health and fitness". The pages never describe the review as medical care or telehealth. |
| 2026-12-01 | Deletion and refund rules as built: unpaid requests deleted after 7 days; automatic full refund if answers haven't reached us within 14 days of payment; other refunds by hand through support. No practitioner "decline" step: she can flag "see a healthcare provider" and the report is still delivered. |
| 2026-12-03 | Training copies only with the separate optional box, asked on every review including follow-ups. Replaces the earlier disclosure-only design. |
| 2026-12-03 | Terms 4.4 asks the buyer to confirm they are 18 or older. Age question C6 stays open. |
| 2026-12-03 | Keep the existing Terms disclaimers unchanged until counsel answers C5. |
| 2026-12-06 | No checkbox for collecting the photos and answers and sending them to the practitioner: paying for the review implies it. The payment screen states it in one sentence above Pay (statement (a) above). Counsel to confirm, C1. |
| 2026-12-06 | The payment screen has one link, "Terms and privacy", to the legal site's front page, in place of three separate links. Counsel to confirm, C3. |
| 2026-12-06 | The optional training box is a short title, "Help GingerBee improve tongue readings with your data", with no line of detail on the screen. What is kept and how is described in the policies linked under the box. Counsel to confirm, C3. |

## Questions

**C1. Separate consents under MHMDA (may change the app before launch).**
RCW 19.373.030 requires consent to collect and a separate consent to share. Since 2026-12-06 the app
has no checkbox for either: statement (a) above sits under the title of the payment screen and the
person then pays. Washington policy, Section 4: "Before you pay for a practitioner review, the app
tells you that your answers and photos go to a licensed practitioner who prepares the review for us".
The practitioner is our processor, and the photos and answers are what the review is made from. Is a
plain statement followed by payment enough, or do we need a checkbox (one, or two: collect; send)?
Putting a box back is a small change but must ship before launch.

**C2. Processor agreement.**
Privacy Section 4: "She acts for us as a service provider: she uses what you send only to prepare your
review for us, under our service agreement. We do not sell your information to her or share it with
her for any other purpose." Washington policy, Section 3: "The following receive it only to process it
on our behalf, under contract, as our processors". What must the service agreement say to make her a
processor under RCW 19.373.060 (and a service provider under other state laws): use only on our
instructions, confidentiality, deletion on request, help with consumer requests, no sale? Does
anything in her license duties conflict with that role?

**C3. Training opt-in and withdrawal.**
Before this change the policy said no AI training on tongue images without a separate opt-in. New
text, Privacy Section 4: "We do not use your tongue images or your GingerBee conversations for research
or to train AI models beyond providing your own service, unless you opt in. The only such opt-in the
app offers today is the optional box on the practitioner review consent screen". On withdrawal: "You
can change the box before you pay. After that, email us before your report is delivered and we will
not make the copy. Copies already made no longer identify you, so they are kept when you delete a
review or your account." (Support runs `reviewadmin training-off`, which works until delivery.) Does
this meet the old promise and MHMDA consent for this use? Do existing users need advance notice under
Privacy Section 9 ("We will notify you of significant changes via email or in-app notification")? Is
keeping copies after withdrawal or account deletion acceptable because they are de-identified? Since
2026-12-06 the box reads "Help GingerBee improve tongue readings with your data" and the screen says
nothing more about it; the detail is in the policies, reached through the one link under the box
("Terms and privacy", which opens the legal site's front page). Is that label specific and informed
enough for this opt-in, or must the screen itself say what is kept? And does the app need its own
direct link to the Washington policy (RCW 19.373.020 asks for a link on the homepage), or is the link
on the legal site's front page enough?

**C4. De-identification.**
Washington policy, Section 3: "We take reasonable measures so it cannot be linked to you, we commit not
to re-identify it, and we will contractually require anyone we share it with not to re-identify it."
The copy has a new random id, the image is re-encoded without metadata, only the month is kept, no
user, request, scan or device ids, no answers or report text, and photos marked as showing the face are
skipped. Does this meet the MHMDA definition of de-identified data?

**C5. Consent (b) and disclaimers.**
Pages describe the review as "a constitution assessment and food guidance; it is not medical care"
(Privacy Section 4, Terms 4.4). Confirm this wording, consent (b) and the report disclaimer (above) keep
the service outside the practice of medicine or East Asian medicine in a way that matters for
liability, and that "licensed practitioner" is accurate given she holds a license and may be seen as
acting under it. Also review the existing Terms disclaimers, which the founder is keeping unchanged
until you answer:
- Top box: "It is not a substitute for professional medical advice, diagnosis, or treatment."
- Section 7: "The information provided should not be used to diagnose, treat, cure, or prevent any
  disease."
Keep, reword, or remove?

**C6. Age.**
Privacy Section 8: "The practitioner review is offered only to adults." Terms 4.4: "By paying, you
confirm you live in Washington State and are 18 or older." The app's birth-date wheel today allows ages
13 and up and does not block under-18 buyers. Is the self-confirmation in the Terms enough, or must the
app block under-18 at the birth-date step?

**C7. Refunds.**
Terms 4.4: "if your answers have not reached us within 14 days of payment, we refund you in full
automatically. For any other refund request, email support@holisticme.app." Terms 4.3 points
practitioner review refunds to 4.4. There is no stated rule for refunds after the practitioner has
started. Is this acceptable under Washington consumer protection law, and do we need to say when we
refuse a refund?

**C8. Residency and storefront.**
Terms 4.4: "adults who live in Washington State and have a signed-in GingerBee account. On iPhone, the
review is offered only in the United States App Store. By paying, you confirm you live in Washington
State and are 18 or older." Anything more needed for visitors to Washington, residents who move away, or Android users
(no storefront limit)?

**C9. Practitioner record retention.**
The pages say deleting your account "deletes all your review requests, answers, the practitioner's
notes, reports and report files" (Privacy Section 7). Does her license require client records to be
kept for a set period? If so, who keeps them (us under the service agreement, or her), and how do we
reconcile that with deletion?

**C10. Access log kept after deletion.**
Privacy Section 7: "We keep records of when the practitioner opened or worked on a request (these
contain no health information)". The log holds actor, action, time and request id (sign-in, views,
saves, submit). Acceptable under MHMDA deletion, or must we delete the rows or remove the request id?

**C11. Copies held by vendors.**
Privacy Section 7: "Stripe keeps its own payment records under its own policies." Privacy Section 7:
"Resend keeps copies of the review emails we sent you, which do not include your photos, answers or
report, for RESEND_RETENTION_DAYS days, then deletes them." (Until 2026-12-18 the report email attached the report PDF;
it no longer does.) Washington policy Section 5 also says "Data on our own systems is deleted with your
account." Does MHMDA deletion require us to have Stripe or Resend delete their copies, and is this
wording enough?

**C12. License for training copies.**
Terms 4.4: "if you tick the optional box on the consent screen for a review, you allow us to keep and
use de-identified copies of that review's photos and the practitioner's notes on them to improve our
tongue analysis". Is that enough, or do we need explicit license wording for the photos?

**C13. In-person link.**
Terms 4.4: "your report may include a link to the practitioner's own practice. A visit there is
arranged and paid between you and her practice, under its own terms. We are not paid for referrals."
Privacy Section 5: "If you choose to visit her practice through the link in your report, that visit is
between you and her practice." With her acting as our service provider for reviews, may she use
anything from a review if the user later books with her practice, and do we need to say so?

**C14. Language.**
The Privacy Policy, Washington policy and Terms are English only. The app shows consents (a), (b), the
training line and the report in Chinese as well (Chinese strings in `review_copy.go`, still to be
reviewed by a native speaker). Is English-only acceptable for Washington users who read the consent in
Chinese? Do the policies need a Chinese version, and which text controls if they differ?

**C37. The line under the practitioner's license.**
(C15 to C36 are the questions your 18 Dec memo answered.) Since backend `a4a25a1`, one line sits directly
under the practitioner's name and license number in the report PDF, the portal preview and the portal's
Sent page, and the app shows it in English and Chinese (app `3725d09`): "General wellness and food
guidance only, not a medical diagnosis." / "仅提供一般养生和饮食建议，不是医学诊断。" Your memo (C18) proposed a longer disclosure: "[Name] is a Washington-licensed East Asian
Medicine Practitioner. On GingerBee, she provides general wellness food guidance only, not medical
diagnosis, clinical treatment or a patient-provider relationship." Is the short line enough beside the
license, or should it be the longer text (or other wording you give us)?

**C38. Records that only show a review exists.**
Several things hold no photos, answers or report content, but do show that a person started or bought a
practitioner review:
- three emails: "Your review from [practitioner] is ready", "We've refunded your tongue review", and the
  reminder to finish sending answers;
- the request record created before payment: email, consent choices, the Washington residency statement,
  and for a follow-up a link to the earlier review (answers and photo choices arrive only after payment);
- the practitioner access log: who acted, the action, the request id and the time (also C10).
The pages now say what each leaves out ("does not include your photos, answers or report") instead of
saying it holds no health information. Does a record or email that only shows someone started or bought a
review count as consumer health data under MHMDA? If so, does that change how Resend is described
(Washington policy Section 3 lists it as receiving "the fact that you bought a practitioner review"),
require a processor contract with Resend, or change what deletion must remove?

**C39. The Chinese word for the practitioner.**
The Chinese app calls the practitioner 医师 or 中医师 in about 40 strings, and her credential line reads
"持证东亚医学执业医师（EAMP）". 医师 alone can read as "physician". Is that acceptable for an EAMP in
Washington, or should it be 中医师 everywhere, or another term such as 东亚医学执业者? The app never calls
her 医生 (doctor) or 营养师 (nutritionist); 医生 appears only when telling the user to see their own
doctor.

## What we need back

1. An answer to each of C1 to C14 and C37 to C39: approve as written, or the change to make.
2. Marked-up edits to any page sentence you want changed. We apply them as new commits on the branch
   and send you the diff.
3. For C1: whether the statement is enough, or a box (one or two) with the exact wording. This changes
   the app and must be settled before the app is submitted.
4. For C2: the clauses the practitioner service agreement must contain.
5. Sign-off that the pages can be published. We publish only after that, then fill `PUBLISH_DATE` and
   `RESEND_RETENTION_DAYS`.
