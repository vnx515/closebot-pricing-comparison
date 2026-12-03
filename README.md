# AI Appointment Setter Comparison: Messaging, Voice or Email — What Each One Really Costs, Which Plans You'd Never Use Up, and Where CloseBot Fits (Plan Table + First-Year Math)

Pick by channel before you compare a single price. Leads that arrive as Instagram DMs, WhatsApp messages or Facebook Messenger chats need a setter that lives inside the inbox. Form fills and inbound calls need one that dials. Cold email replies need an email-first SDR, and no amount of per-minute savings makes a voice platform good at answering DMs.

CloseBot competes in the first group, and it prices itself in messages rather than minutes: the Free plan includes 100 messages a month with $0.08 per message after that, and paid plans raise a monthly message ceiling instead of selling you blocks of call time.

There's a second bill you won't see on the plan card. CloseBot V2 runs on your own OpenAI or Anthropic API key, so token spend goes to the model provider, not to CloseBot. A message bill of $24 a month can sit next to a model bill of similar size once an agent starts handling long threads. That one detail changes the math more than any feature comparison, and almost none of the "best AI appointment setter" listicles mention it.

Below: CloseBot's three plans as published, a realistic first-year cost for the main options including setup fees and per-attempt charges, and a channel-by-channel sort so you can skip the tools that were never going to fit.

> **Short version:** if your leads come in as DMs and you already run HighLevel or HubSpot, start on CloseBot's Free plan (100 messages a month, $0.08 per message over), measure your real token cost for two weeks, then move up when the 100-message cap becomes the thing that's blocking you. 👉 [See CloseBot's current plans and message ceilings](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, line by line

CloseBot sells three plan types: Free, Business and Agency. They differ in who holds the client relationship, not in whether the agent can book a meeting.

| Plan | Messages included | What you pay | Best for | Start here |
| --- | --- | --- | --- | --- |
| **Free** | 100 messages a month | $0, then $0.08 per message above the cap | One business testing a single DM flow | [Start on the CloseBot Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500 messages on any paid tier, with the ceiling raised monthly for better bulk rates | Monthly fee scales with the ceiling you choose; overage runs at 2× your per-message rate, drawn from a wallet | A single business handling Instagram or WhatsApp conversations at volume | [Check Business plan pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Re-billable message volume; the plans page advertises up to 100k AI replies at the top end | Vendor lists a flat $0.012 per message that you mark up to clients; 7-day agency trial | Agencies reselling appointment setting as a service | [Compare the Agency plan](https://closebot.com/plans?fpr=li87) |

Two numbers worth flagging before you budget. First, CloseBot's help docs still quote $0.006 per message for agencies while the plans page quotes $0.012. Second, the Agency tier's white-label client portal and re-billing setup are the actual reason agencies pay more, since the Business plan doesn't expose either.

### The charges that live outside the plan table

| Detail | What it does to your bill |
| --- | --- |
| **Your own API key** | V2 requires your OpenAI or Anthropic key. Model tokens are billed by the provider and are not covered by any CloseBot plan. |
| **What counts as one message** | One message equals one segment, unless you use the Agent Node, which bills token costs instead and can charge several segments per message. |
| **Knowledge library** | Billed on text size only, roughly 1MB per 1,000 pages of text. Video uploads bill on the transcript. |
| **Integrations** | Native HubSpot and HighLevel. Reviewers describe booking into the connected calendar and following up in HighLevel. |
| **Trial** | 7 days on the Agency plan; the Free plan needs no commitment. |

If you want a fixed monthly number before you talk to anyone, CloseBot is harder to budget than a $99 flat plan. The ceiling you pick sets the fee, the overage rate is 2× your per-message rate, and the model bill rides on top. What you get for the trouble is a setter that can hold a real sales conversation inside a DM thread rather than firing a Calendly link and hoping.

## What a first year actually costs, including the parts the price page hides

Headline rates are quoted per month or per minute, and the first invoice is rarely either. Here's the arithmetic for five common setups at a volume a small team would plausibly run: 400 messages a month for DM tools, 1,000 call minutes a month for voice.

**CloseBot Free, 400 messages a month.** 100 messages are included. The other 300 bill at $0.08, so $24 a month, or $288 for the year. Add your OpenAI or Anthropic token bill, which depends on the model and how often the Agent Node fires, so it can't be quoted from a pricing page. This is the cheapest entry in the comparison and the only one where you can see the entire bill before you commit.

**CallSetter AI Starter, 1,000 minutes a month.** $497 a month plus a one-time $997 setup fee. Year one is $497 × 12 + $997 = **$6,961**. Year two drops to $5,964. Overages run $0.45 to $0.55 per minute, so a busy month is expensive in a way the plan page doesn't emphasise.

**Outbound System.** $1,499 a month at the entry tier with $0 setup, month-to-month, 10 working days' notice to cancel. That's **$17,988** in year one for 5,000 dials and 50 local numbers.

**Retell at the advertised $0.07 per minute.** The $0.07 is the floor of a stack: $0.055 for voice infrastructure, $0.045 for GPT-4.1, $0.04 for an ElevenLabs Flash voice. Put together that's $0.14 per minute before telephony, and Twilio adds $0.015. Realistic rate: **$0.155 per minute**, or $155 for 1,000 minutes, against $70 at the headline figure. Numbers cost $2 a month, branded outbound $0.10 a call, and silence or hold time is billed like speech.

**Bland Start.** $0.14 per minute covers the model, transcription and speech with no platform fee, so 1,000 minutes is $140 before phone charges. Bland also bills a $0.015 minimum on **every outbound attempt** through its telephony, including calls nobody answers. Dial 2,000 numbers to have 1,000 conversations and you've added $30 to the month for calls that never happened.

The pattern holds across the field. Per-minute tools look cheaper until you add the model, the voice, the phone line and the failed attempts. Done-for-you services look expensive until you count the hours you'd spend building prompt flows. CloseBot sits in the middle: message pricing you can predict, plus a model bill you can't.

## Sort the field by channel, then by who does the building

Three splits decide most purchases, and every listicle collapses them into one ranking.

**Messaging versus voice versus email.** WhatSetter works only in messaging apps and says so, at $29 a month for Instagram and Messenger or $119 for WhatsApp with 2,000 AI replies and a 7-day trial on a real number. SetSmart targets coaches selling in DMs at $25 for 250 messages, $97 for 1,000, $297 for 4,000. Conversica is email-first, with no dialer or chatbot. Retell, Bland and Vapi sell phone infrastructure and nothing else.

**Finished tool versus platform.** CallBooker starts at $39 a month for 200 minutes, $99 for 550, $249 for 1,500, with Twilio billing calls straight to your account and roughly 15 minutes to go live. Vapi charges $0.05 a minute for orchestration and leaves you assembling the language model, voice, transcriber and carrier into something that works.

**Self-serve versus done-for-you.** Outbound System and CallSetter AI write and tune the script for you. Retell and Vapi hand you a builder. CloseBot sits closer to self-serve, with a template library and a builder rather than an implementation team.

| Tool | Channel | Entry price | Pricing model | Picks up where CloseBot doesn't |
| --- | --- | --- | --- | --- |
| WhatSetter | WhatsApp, Instagram, Messenger | $29/mo (IG + Messenger); $119/mo with WhatsApp | Flat, replies included | You want a finished DM setter with no API key to manage |
| SetSmart | Instagram, WhatsApp, Messenger | $25/mo for 250 messages | By AI message, with top-ups | Low-volume DM selling on a tight budget |
| HighLevel | SMS, WhatsApp, IG, Messenger, chat, voice | $97/mo + $50 or $97 AI add-on | Platform plus AI plus usage | You already run your CRM there and want one bill |
| Smith.ai | Phone (inbound) | Free for 25 calls/mo, then $3/call; Pro $150/mo for 75 | Per call | You need a real free tier for inbound calls |
| CallBooker | Phone | $39/mo for 200 minutes | Platform fee plus Twilio | You want live calendar booking on calls without building |
| Retell | Phone | $0.07–$0.31/min + $2/number | Metered, self-built | You have developers and want control of the stack |
| Bland | Phone | $0.14/min Start; $299/mo + $0.12/min Build | Metered | You need high concurrency and a top-ranked voice |
| Synthflow | Phone | From $30,000/year | Enterprise contract | You're a call centre, not a small team |
| 11x | Voice, email, chat, SMS, WhatsApp | From $5,333/mo (Julian voice) | Annual plan | You want a managed enterprise SDR and don't mind the price |
| Conversica | Email, SMS | Estimated ~$2,999/mo on annual terms | Annual contract | You're reviving thousands of dormant CRM leads |

HighLevel deserves a specific note because so many CloseBot buyers arrive from there. Its CRM is $97 a month and the AI Employee add-on runs $50 or $97 on top, covering calls, SMS and chat in one account. Its Trustpilot score is 4.9 across 15,268 reviews, though those reviews skew toward praise for support staff, while Capterra sits at 4.1 from 90 reviews with ease of use at 3.7. One reviewer's summary of the interface: "Took a while to navigate, there are a lot of features, many I did not need."

## The limits that only show up after you've paid

**Your model bill is real and variable.** CloseBot's own documentation is unusually direct about this: V2 requires your own API keys and does not cover AI provider costs. Anyone comparing CloseBot's message rate to a competitor's flat plan without adding token spend is comparing two different things.

**Segment billing punishes clever agents.** The Agent Node unlocks longer instructions and more tools, and switches you from segment billing to token billing, which can mean several segments charged per message. Sophisticated flows cost more per conversation than simple ones, by design.

**Enterprise features hide behind enterprise contracts.** Bland's number pools, calendar-booking guardrails, warm transfers, SSO, BAA and data residency are Enterprise-only. On the self-serve Start and Build plans you get the voice and the API, not the safety rails.

**Marketing uptime and contract uptime diverge.** Synthflow's enterprise page advertises 99.99% uptime while its service terms specify "P90 ≤ 2,800 ms bot response time." Retell markets above 99.9% uptime while its contract commits to 99.5% on commercially reasonable efforts, with up to six hours of scheduled maintenance a month. If uptime is in your buying criteria, read the contract clause, not the landing page.

**Synthflow no longer has a self-serve door.** Since it moved to enterprise contracts starting at $30,000 a year, small teams are priced out entirely. It's worth knowing before you fall in love with the demo.

**Compliance is on you.** AI voice calls to people who haven't agreed to hear from you can breach US robocall rules, which is why most voice tools are pointed at inbound calls and opted-in leads. Text-based tools carry TCPA and A2P 10DLC obligations. CloseBot's DM workflows inherit whatever consent story your Instagram and WhatsApp traffic already has.

**Reviews of CloseBot itself are mixed, and specific.** Public reviews praise setup speed and lead qualification ("Speed to lead, easy to use, easy to train, easy to customize" on G2) and one G2 reviewer credits it with generating over $500k in GCI for real estate clients. The complaints are just as concrete: bugs and glitches that cause timeouts or leave messages unsent, occasional downtime and slow page loads, support that one Trustpilot reviewer called "horrible" after waiting six months for chat history, and a G2 note that the agent offered only a few time slots per day while the connected HighLevel calendar showed more availability. Test the slot logic on your own calendar before you point it at live leads.

## Questions buyers actually ask

**How much does an AI appointment setter cost per month?**
The range runs from $0 to over $5,000. CloseBot's Free plan and Smith.ai's 25 free calls cost nothing. Messaging tools cluster at $25 to $119. Ready-made voice tools run $39 to $249 a month plus telephony. Developer platforms bill $0.07 to $0.31 a minute. Managed services start around $1,499 a month, and enterprise contracts such as Synthflow's begin at $30,000 a year.

**Can it check my calendar and book the meeting during the conversation?**
The good ones can. CallBooker checks live availability in Google Calendar or Calendly and books during the call. Smith.ai's free tier includes AI scheduling through Calendly and similar tools. CloseBot books into the calendar connected through HighLevel or HubSpot, which is exactly where that slot-visibility complaint came from. Ask for a live test on your own calendar, not a recorded demo.

**Can I call people who never opted in?**
Legally risky in the US, and most vendors won't help you do it. CallSetter AI states outright that it doesn't work cold lists. Verse.ai builds TCPA and A2P 10DLC tooling around opted-in leads. If cold outbound is your motion, you need a provider that handles number rotation and disclosure, and you need to accept the compliance exposure yourself.

**Can a DM setter replace a voice agent?**
Only if your leads arrive as messages. One vendor's analysis of 442,408 tracked dials found 50.5% of booked meetings came from attempts two through nine, which is an argument for a follow-up machine, not for any particular channel. Harvard Business Review's finding that contacting a lead within an hour makes it nearly seven times more likely to qualify points the same way: whoever answers first wins, and for DM-first businesses that's a chat agent at 11pm.

**Does CloseBot work without HighLevel?**
It has native HubSpot and HighLevel integrations, and the reviews that mention booking describe calendars connected through those platforms. If you run neither, budget time to confirm your stack is supported before you build an agent.

## How to decide

Match the tool to where the lead lands, then to how much building you're willing to do.

Leads in Instagram, WhatsApp or Messenger, already on HighLevel or HubSpot, and you want to own the agent → CloseBot. Start free, watch the message counter and the token bill for two weeks, then pick a Business ceiling above your real monthly volume so the 2× overage never triggers.

Same channels, no appetite for API keys → WhatSetter at $119 for WhatsApp or $29 for Instagram and Messenger, or SetSmart at $25 if volume is low.

Inbound phone calls on a small budget → Smith.ai's free 25 calls a month, then Pro at $150 for 75.

Form fills that need a call in seconds, no developers → CallBooker at $39, accepting that Twilio bills you separately.

Developers who want the whole stack → Retell, Bland or Vapi, with the per-minute arithmetic above in hand.

Before you pay anyone, confirm two things: what happens when the trial ends, and what the overage rate is. CloseBot's Agency trial runs 7 days, the Free plan carries no commitment, and overage is charged at twice your per-message rate from a wallet, so a bad week is recoverable rather than billed at a surprise rate. 👉 [Check CloseBot's plans and start on the free tier](https://app.closebot.com/a?fpr=li87)
