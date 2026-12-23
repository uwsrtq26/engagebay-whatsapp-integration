# EngageBay WhatsApp Marketing: What the Integration Actually Does, What Messages Really Cost, and Who Should Bother Setting It Up

If you're running marketing, sales, and support inside EngageBay and wondering whether you can add WhatsApp to the mix, the honest answer is: yes, but not the way most vendor pages make it sound. EngageBay does not connect to WhatsApp directly. Every message runs through your own Twilio WhatsApp business number, and EngageBay bills you SMS credits on top of Twilio's rates. That single fact changes the math for a lot of teams, so let's get it out of the way early and then walk through what the integration can actually do, how setup works, where it falls short, and whether it makes sense for your situation.

## The short version

- You can send one-to-one messages, bulk broadcasts, scheduled sends, and workflow-triggered WhatsApp messages from inside EngageBay, and replies, delivery statuses, and new leads flow back into the CRM.
- You must already have (or create) a Twilio account with a WhatsApp business number. There is no native connection to WhatsApp Business Platform.
- Messaging costs come from two places: Twilio's own per-message rates plus a charge of $2 per 1,000 SMS to EngageBay.
- None of EngageBay's public pages state which plans include the WhatsApp integration, so verify with support before committing to a specific tier.

## EngageBay plans and what they cost

Here's the full plan lineup from EngageBay's official pricing pages, checked in early December 2026. All All-in-One prices are per user per month, in USD. Yearly and two-year billing are billed upfront.

| Plan | Monthly | Yearly | 2-year | Contacts | What you gain at this tier |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | — | 250 (15 users max) | 1,000 branded emails, 20 AI conversations/mo, 1 landing page |
| Basic | $14.99 | $13.79 | $12.74 | 500 | 3,000 branded emails, 100 email sequences, 15 calling credits |
| Growth | $64.99 | $59.79 | $55.24 | 5,000 | Marketing automation (10 workflows, 15 nodes), A/B testing, custom landing-page domains |
| Pro | $119.99 | $110.39 | $101.99 | 10,000 | 100 workflows (50 nodes), call recordings, proposal analytics, phone support |

Two things worth knowing before you pick:

- If you only need part of the product, EngageBay also sells separate suites: Marketing from $11.04 and CRM & Sales Bay from $11.04, while the Service Bay help desk is free.
- There's no free trial advertised on the All-in-One page — the Free plan is the test. Annual plans carry a refund policy: full refund for unused months within 3 days of payment, 50% plus account credit within one month, nothing after two months.

👉 [Compare the plans and grab the one that fits on EngageBay's official pricing page](https://www.engagebay.com?ref=5384897559265280).

One caveat specific to WhatsApp: EngageBay's marketing and help pages don't name the plan that includes the WhatsApp integration. Before you buy a tier specifically for WhatsApp, ask support directly which plans support it, or start on Free and test whether the Twilio gadget appears in your account.

## What the WhatsApp integration actually does

The feature set is genuinely useful if WhatsApp is one of several channels you run. Here's what EngageBay documents:

**One-to-one chat inside the CRM.** Reps reply to customers live from a conversation window inside EngageBay, with the full history sitting on each contact's timeline next to their emails, chats, and tickets. Several agents can work the same conversation, which suits teams sharing a single sales or support number. You can send text, photos, videos, and URLs.

**Bulk and scheduled broadcasts.** You can blast a message to any segment or your full list in one send — EngageBay's broadcast engine handles personalized or mass sends, now or scheduled. For flash promos, appointment reminders, or re-engagement pushes, this is the core "WhatsApp marketing" use case.

**Workflows that fire WhatsApp messages.** A workflow can send a message after a sign-up, a link click, or a deal moving stages. The direction also works in reverse: a message's content and status can act as a trigger that sends an email, creates a task, or assigns the inquiry to a team member. That two-way automation is what separates a real CRM integration from a bolt-on chat widget.

**Automatic lead capture.** New leads from WhatsApp conversations get added to the CRM on their own, with a desktop notification for incoming messages. The docs don't specify which contact fields get filled in, so run a test lead through and check what lands on the record.

**Status tracking you can search.** Every outbound message gets stamped as sent, delivered, read, or failed in a single activity feed, searchable and follow-up ready.

**Message templates.** You can create and store reusable templates in EngageBay. One gap to note: the documentation doesn't describe how WhatsApp's own template approval process fits in — on WhatsApp Business Platform, message templates generally need to be approved by Meta before use outside the 24-hour reply window. If your marketing plan depends on outbound template messages, confirm this workflow with support first.

## What messages actually cost

This is where the "gotcha" lives, and it's two layers deep:

1. **EngageBay's fee:** $2 per 1,000 SMS credits, purchased from the billing section. That's EngageBay's cut for routing through its integration.
2. **Twilio's fee:** Twilio bills its own WhatsApp usage separately, and EngageBay's pages don't publish those rates — they vary by country and message type. Check Twilio's pricing for your market before you forecast costs.

So a bulk campaign to 5,000 contacts costs roughly $10 in EngageBay credits alone, before Twilio's charges. For moderate volumes that's cheap; for WhatsApp-heavy marketing programs, add it up over a year and compare against a dedicated WhatsApp marketing platform.

## How to set it up: five steps across two products

Setup runs through Twilio first, then EngageBay. The help documentation doesn't give a time estimate, but it's five discrete steps:

1. In Twilio, open Programmable Messaging → Settings → WhatsApp Settings and enter your details.
2. In Twilio, open the Sandbox environment for WhatsApp and enter the details there too.
3. In EngageBay, go to Preferences → Gadgets → Twilio and connect your Twilio account.
4. In EngageBay, go to Account Settings → Integrations → SMS and integrate WhatsApp using the same Twilio account details.
5. Open the billing section and purchase SMS credits — EngageBay needs them to send.

The first two steps happen entirely in Twilio, which tells you where the real plumbing sits: your number, your Twilio account, EngageBay as the layer on top.

## Where the integration stops

A few limitations you won't find front-and-center on the marketing page:

- **Only Twilio WhatsApp business numbers work.** If your number sits with another WhatsApp BSP or a provider like 360dialog, the documentation offers no route. There's no direct connection to WhatsApp.
- **Plan availability is undocumented.** No EngageBay page I checked names the tier that includes WhatsApp.
- **The docs disagree on detail.** The older setup article (last updated over a year ago) walks through a Twilio sandbox, while the newer marketing page describes SMS blasts and WhatsApp in the same breath. The two pages describe different feature sets — the newer one adds bulk sends and status tracking; the older one adds templates and triggers. Test each feature you actually depend on rather than trusting either page alone.
- **No mention of syncing existing chats.** The docs say incoming messages land on the contact timeline going forward, but say nothing about importing conversations from before you connected.
- **WhatsApp template approval isn't covered.** As noted above, plan around this if outbound templates are central to your marketing.

An independent review site (WeekCRM) rates the connector 3 out of 5 for exactly these reasons: two-way chat, bulk sends, and workflows all work, but only through your own Twilio number and paid credits, with plan availability undocumented. For context on the platform overall, Capterra reviewers rate EngageBay's ease of use at 4.5, and the recurring praise centers on having marketing, sales, and support in one place rather than on WhatsApp specifically.

## If the native integration isn't enough

Two third-party tools extend EngageBay's WhatsApp story, and it's worth knowing they exist before you rule the platform out (or in):

- **BotPenguin** adds AI chatbots across WhatsApp, Instagram, Facebook, Telegram, and your website, then creates or updates EngageBay contacts and deals with the full chat history attached. It works on all EngageBay paid plans via webhooks, has a free tier, and can enroll chatbot-qualified leads into email sequences or create helpdesk tickets.
- **AeroChat** connects through EngageBay's public REST API and handles WhatsApp inbound with extras the native integration lacks — voice-note transcription, automatic support ticket creation and status replies, returning-contact recognition, and deal creation for qualified leads.

If your WhatsApp strategy is chatbot-first or spans multiple channels, one of these layers on top of EngageBay may serve you better than the native Twilio route. If you mainly need outbound broadcasts and workflow-triggered messages beside your email marketing, the native integration covers it.

To be fair to the alternatives: if WhatsApp is your primary marketing channel and you don't want a Twilio account at all, a dedicated WhatsApp marketing platform connected to whichever CRM you use will be a cleaner fit than forcing this integration. And if you don't need WhatsApp but want marketing automation on a budget, EngageBay still competes well — Growth at $64.99 is where automation, A/B testing, and custom landing-page domains begin, and the free plan lets you test the core before paying.

## Who this makes sense for

The integration fits a specific profile well: you already run contacts, campaigns, deals, and tickets in EngageBay, you have or can get a Twilio WhatsApp business number, your message volume is moderate, and you want WhatsApp sitting beside email in the same inbox and the same workflows. For that team, being able to trigger a WhatsApp message on a deal-stage move, see replies on the contact timeline, and capture leads automatically — without buying another platform — is worth the setup afternoon and the per-message fees.

It's the wrong fit if you have no Twilio account and don't want one, if you expect a native WhatsApp Business Platform connection, if you need heavy outbound template messaging with a documented approval workflow, or if WhatsApp messaging volume is large enough that the stacked fees (EngageBay's $2 per 1,000 plus Twilio's rates) outgrow a purpose-built WhatsApp tool.

If you're in the first camp, the free plan is the cheapest way to confirm the Twilio gadget appears in your account before you spend anything: 👉 [start testing on EngageBay's free plan](https://www.engagebay.com?ref=5384897559265280). And if you've already settled on a paid tier, 👉 [the All-in-One pricing page](https://www.engagebay.com?ref=5384897559265280) is where you'll pick between monthly, yearly, and two-year billing — with the yearly toggle at roughly 8% off and two-year at 15%.

One last practical tip before you commit: run one test message end to end — send, reply, check the timeline, check the activity feed — and confirm which plan tier your account needs for the integration to appear. The features documented on the marketing pages are real, but EngageBay's own help docs and marketing pages don't always tell the same story, and ten minutes of testing beats a month of assumptions.
