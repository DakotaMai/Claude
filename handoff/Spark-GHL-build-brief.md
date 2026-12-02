# Spark: get it ready for ads (GHL build brief)

Paste this whole brief into a new Claude in Chrome chat while you're logged in to the **Ember** sub-account in GoHighLevel. Attach `Ember-SparkAudit-GHL.html` too.

---

## Instructions for Claude

Hi Claude. I'm Viki, and I run Ember by Victoria Lewis. I'd like your help building my Spark membership journey in my GoHighLevel sub-account "Ember", so it works end to end before I start running ads. A read-only audit on 2 December found the gaps listed below.

**How to work with me**
- Do one fix at a time. Before each one, tell me in a couple of lines what you're about to change.
- **Ask me before you publish a workflow, delete anything, turn on payments, or send any email or SMS.** Saving drafts and creating fields is fine without asking.
- Don't touch anything belonging to LJL Coaching (calendars, workflows, pages or tags marked LJL).
- After each fix, tell me what you did and anything I need to check.
- If a screen doesn't match what this brief expects, stop and tell me. Don't guess.
- My copy rules for anything customers see: UK English, casual and warm, no dashes as punctuation, never the "No X. No Y. Just Z." pattern, and don't name GoHighLevel (say "your platform").

**Ask me these three questions first**, because the answers change the build:
1. Where do members go after paying? My leaning is a course and community in GHL Memberships in this Ember account, with access granted automatically on purchase. The other option is Podia.
2. How does each member's own account get created? My leaning is by hand for now: payment sends me a notification to create it and load the right snapshots. SaaS mode can come later.
3. Can the old £27 "Spark" digital product be archived?

---

## What Spark is

- **Spark (monthly):** £75 a month including VAT.
- **Spark Plus (annual):** £750 a year including VAT, so two months free.
- **Every member gets** their own platform loaded with snapshots that fit their Setup Audit answers, the full DIY setup course, and help from real people in the community, run by a community manager.
- **Spark Plus also gets** a personal setup plan from me.
- **Not included:** calls, check-ins or done-for-you building.

**The journey:**
1. They pay.
2. They get a welcome email with their login, course access and the Setup Audit link.
3. They do the Setup Audit, about 15 minutes.
4. I load their account with the right snapshots.
5. Spark Plus members also get their setup plan by email.

## What already exists in Ember

- **Product:** "Spark Membership", with prices "Spark – Monthly Payment" at £75.00 and "Spark Plus – Annual Payment" at £750.00. Check both are set as **recurring**.
- **Payments:** Stripe is connected, with live and test modes enabled.
- **Sales page:** "Spark" on the Ember website (/spark). Its "Join monthly" and "Join annual" buttons currently link to `#`.
- **Workflow:** "Spark: Welcome email" in the SPARK folder, still a Draft. It triggers on the old £27 "Spark" product, has one email ("Welcome to Spark - let's get you settled in 🔥"), and the sender name and email are blank.
- **Pipeline:** Lead Pipeline already has an "Onboarding Spark" stage, and "Active Client" and "Complete" after it.
- **Tags and fields:** a "spark" tag already exists. The custom fields utm_source, utm_campaign and utm_content also exist.
- **Email:** the sending domain email.victorialewis.co.uk is set up, but warm-up hasn't been started.

## The fixes, in order

### 1. Checkout
Create an order form (or two payment links), one for each Spark Membership price. Set both as recurring subscriptions on live Stripe. Make sure the order form captures first name, last name and email, plus UTM values if it can. Show me before switching on live payments.

### 2. Sales page buttons
On the /spark page, point "Join monthly" at the monthly checkout and "Join annual" at the annual one. Ask me before publishing the page.

### 3. Spark purchase workflow
Rebuild "Spark: Welcome email" (or make a new "Spark: Purchase" workflow):
- **Trigger:** Order Submitted (or Payment Received) for the product "Spark Membership", not the £27 one.
- **Tags:** add `spark`. For the annual price, also add `spark-plus`. An If/Else on the price name or amount works for this.
- **Deal:** create or update an opportunity in Lead Pipeline at "Onboarding Spark", with its value set to the amount paid.
- **Notification to Viki:** "New Spark member: create their account and send the Setup Audit". For Spark Plus, add "Spark Plus: setup plan due after their audit".
- **Access:** grant course and community access, depending on my answer to question 1.
- **Welcome email:** see fix 4.
- **Settings:** stop on response off, and allow re-entry off.

Leave it as a Draft until I've seen it. Then test it with a Stripe test-mode purchase before publishing.

### 4. Welcome email
- **Sender:** Viki, from my main business email address.
- **Content:** keep my existing wording, but:
  - replace the login link with the real member login (from question 1)
  - add the Setup Audit link, with the member's details in it:
    - Monthly: `https://victorialewis.co.uk/spark-audit?email={{contact.email}}&contact_id={{contact.id}}&first_name={{contact.first_name}}&plan=monthly`
    - Annual: the same link ending `&plan=annual`
- **Spark Plus version:** the annual email should also say their personal setup plan follows once they've done the audit.

Show me the email before saving it into the workflow.

### 5. Course and community
Depending on question 1, set up the course (the DIY setup course, with modules such as Getting started and Automations) and a community group. Then link access to the Spark Membership product. Show me before anything is published.

### 6. Spark Setup Audit
1. **Contact custom fields** (folder "Spark audit"). Use these exact names:

   | Field | Type |
   |---|---|
   | Spark audit answers | Multi Line |
   | Spark audit scores | Multi Line |
   | Spark top three | Single Line |
   | Spark roadmap | Multi Line |
   | Spark plan | Single Line |
   | Spark admin hours | Single Line |
   | Spark priorities | Single Line |
   | Spark one thing | Multi Line |
   | Spark tried already | Multi Line |

2. **Workflow:** create "Spark: Setup Audit" with an **Inbound Webhook** trigger. Copy the webhook URL and give it to me.
3. **The page:** create a page at `/spark-audit` on the Ember website, with a full-width Custom Code element. Paste in the attached `Ember-SparkAudit-GHL.html`, then at the top of its script set:
   - `WEBHOOK_URL`: the webhook URL from step 2
   - `UPGRADE_URL`: the annual checkout, for monthly members who want to upgrade
   - `VIDEOS_URL`: the course page
4. **Test:** open the page with test details in the link and submit it once. Then click "Fetch Sample Requests" on the webhook trigger so the fields show up.
5. **Then add these workflow steps:**
   - Create or Update Contact, matching on email.
   - Update Contact Field for each Spark field:

     | Field | Value |
     |---|---|
     | Spark audit answers | `{{inboundWebhookRequest.answers_summary}}` |
     | Spark audit scores | `{{inboundWebhookRequest.scores_text}}` |
     | Spark top three | `{{inboundWebhookRequest.top_three}}` |
     | Spark roadmap | `{{inboundWebhookRequest.roadmap}}` |
     | Spark plan | `{{inboundWebhookRequest.plan_name}}` |
     | Spark admin hours | `{{inboundWebhookRequest.admin_hours}}` |
     | Spark priorities | `{{inboundWebhookRequest.priorities}}` |
     | Spark one thing | `{{inboundWebhookRequest.most_want_sorted}}` |
     | Spark tried already | `{{inboundWebhookRequest.tried_already}}` |

   - Add the tags `spark-audit` and `spark-load-snapshots`.
   - Send an internal notification to Viki with their top three and roadmap, so the right snapshots go in.
   - Add an If/Else on `{{inboundWebhookRequest.plan}}` is `annual`. If yes, add the tag `spark-setup-plan` and notify Viki: "Write their personal setup plan".

### 7. Email warm-up
Start domain warm-up for email.victorialewis.co.uk (Settings, Email Services).

### 8. Smaller fixes
- **Health Check workflow:** it checks a field called `spark_fit`, but the custom field's key is `sparkfit`. Show me exactly what the condition checks, and what the Health Check webhook sample request actually contains, before changing anything.
- **Health Check answers:** create a contact field "Health Check answers" (Multi Line). In "Health Check Results & Follow Up", add Update Contact Field: Health Check answers = `{{inboundWebhookRequest.answers_summary}}`.
- **Ignite purchase email:** "Ember purchase: Welcome" has an email with an empty subject. Suggest one and ask me.
- **Calendar triggers:** "Disco Call Confirmation + Reminder" and "Client Meeting Confirmation + Reminder" both trigger on "Client Call Booked". Show me both triggers and filters, and tell me which calendar each should use.
- **Tidy up:** list these for me to approve before deleting anything:
  - the two test deals named "Victoria" at Health Check Complete
  - the custom fields "Player Name" and "Player Age"
  - the business field "Test"
  - the unused "MASTERCLASS: delivery" draft
  - the old £27 Spark product (archive rather than delete)

### 9. Nice to have, after the above
Only build these if I say yes:
- **Spark payment failed:** an email asking them to update their card, plus a notification to me.
- **Spark cancelled:** remove the `spark` tag, add `spark-cancelled`, move the deal to Complete, and send a short "sorry to see you go" email with one question asking why.
- **Spark Plus renewal:** a reminder email 30 days before their annual renewal.

## When everything is done
Give me a short summary of what you built, what's still a Draft, and a final test: a test-mode purchase all the way through. Check that the welcome email arrives, the tags and deal appear, the audit link opens with my details filled in, and submitting the audit fills in the Spark fields.
