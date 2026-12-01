# PRD: Ring Ahead Agent

**Status:** demo built, not piloted. **Owner:** Srishti Chaudhary. **Companion docs:** [README](../README.md) (how it works), [one-pager](one-pager.md) (what I learned building it).

All platform behavior in the demo is a fictional platform called "Relay". The market research below comes from public sources on large US delivery platforms; most of it is vendor-run or academic, and [Section 12](#12-sources-and-caveats) says which.

## 1. Summary

| | |
|---|---|
| **Problem** | Drop-off questions (which building, what's the gate code, leave it or hand it over) come up when the delivery partner arrives, while they're driving or standing at a door. |
| **Proposal** | After pickup, a voice agent calls the customer right away when the drop-off is likely to be unclear, gets a structured answer in under a minute, and writes it to the delivery partner's screen before they arrive. |
| **Buyer** | The delivery platform. A failed handoff is usually the platform's own cost, not the restaurant's. |
| **Why now** | Real-time voice agents can make a short, scoped call cheaply enough to use on a fraction of orders. |
| **Opportunity** | Illustrative: at 0.1–0.5% of orders refunded for handoff failure, about $100M–$510M a year in refunds alone for one large platform. This is an assumption, not a measurement (Section 6). |
| **Key idea** | The hard part isn't the call. It's deciding when a call is worth making, and moving the question from the door to the drive. |

## 2. Problem

The handoff question is asked at the wrong time (arrival), by the wrong person (a driving delivery partner), through the wrong channel (a text nobody sees).

| Moment | What the delivery partner does | What goes wrong |
|---|---|---|
| Driving to the customer | Glances at notes, maybe texts the customer | Texting while driving is unsafe, and most skip it |
| At the address, note unclear | Texts or calls the customer | The customer isn't looking at their phone, so the delivery partner waits, often unpaid |
| Customer doesn't respond | Guesses, leaves it somewhere, or contacts support | Missing-order complaints, refunds, cold food, support cost |

## 3. Who feels it

| Party | Pain |
|---|---|
| Delivery partner | Safety risk, lost time between orders, lower earnings, pressure from completion-rate targets |
| Customer | Food left in the wrong place, or a stressful scramble at the door, and being asked for directions despite entering a correct address |
| Platform | Refunds, redelivery, support tickets, delivery partner churn |
| Restaurant | Missing items and ignored instructions: in one survey, 70.2% of restaurants called them common or extremely common |

## 4. Industry findings

### 4.1 Time: finding the drop-off point is slow

- 72% of delivery drivers take more than 4 minutes to find the exact drop-off location for a typical delivery, 36% take more than 7 and 14% more than 10 (US survey, n=219, mostly parcel).
- In apartment buildings, finding the right door can take up to 30 minutes, against about 30 seconds at a single-family home.
- Nearly 75% of food-delivery drivers said they needed some communication with customers, and 59% use a phone call when something like an incorrect address comes up.
- A parcel carrier reports address issues cause up to one-third of failed deliveries.

### 4.2 Safety: customer contact pulls phones into the driver's hands

- Gig-economy workers are about 4× as likely as other drivers to use smartphone apps regularly while driving (IIHS, n=2,013 US drivers).
- Hands-free is not a full fix: cognitive distraction, such as programming navigation, is still a risk. This is why the agent removes the task instead of making it hands-free.
- Food delivery riders were 2.49× as likely to use a phone while moving (Malaysia, 4,950 riders observed). 40% of gig couriers using an app found it distracting while riding or driving (UK).
- Counterpoint: a Brisbane study did not find bicycle food delivery riders take more risks than private riders.
- **Gap:** I found no US crash data tied to contacting customers. The claim I make is "gig drivers use phones far more while driving, and customer contact is one of the reasons", not "N crashes are caused by this."

### 4.3 Money: dead time and dead ends

- When a customer can't be reached, at least one large platform has the delivery partner mark "customer unavailable", then runs a timer to let the customer come out. That wait is the dead time this product removes.
- That platform's policy is that alcohol can never be left unattended: if the customer is unavailable, it goes back to the store or is disposed of. A wasted trip and lost product, and the strongest case for calling ahead on alcohol.
- Delivery partners report not being compensated for long waits, and completion-rate requirements (around 90% on one platform) and lateness penalties build pressure to text while driving.
- Parcel benchmark: a failed delivery costs about $17.20, and 8% of last-mile deliveries fail on the first attempt.

### 4.4 Customer behavior: people want the problem fixed fast, by phone

- 93% want a problem resolved in 10 minutes or less, and 80% would prefer that contact to be a phone call.
- Customers' top complaints include wrong order (37%), cold food (36%), the driver needing directions (33%) and food not arriving (26%). Many were irritated at having to give directions despite entering the correct address.
- A driver's own words, the problem in one line: "I delivered the food to the wrong person because they would not pick up the phone and someone else took it."

## 5. Why the platform pays

A failed handoff lands on the platform, not the restaurant. In general, restaurants pay for missing or wrong items, while the delivery app pays for cold or damaged food and late deliveries. At least one major platform lists "customer never received order" as a refund it does not charge back to the merchant (unless the restaurant used its own delivery staff). That makes the platform both the party with the incentive to fix handoffs and the natural buyer.

A confirmed handoff is also evidence. If a customer confirmed "Building C, leave at door" on a recorded call, a later "never received" claim is easier to judge. This matters because refund abuse is reported as about 48% of fraud found on food delivery platforms, and food and delivery chargebacks were reported up 31% year over year in Q1 2023 (both from fraud-prevention vendors, so directional).

## 6. Opportunity size

No public number exists for the share of orders refunded because of a handoff failure, so this is a labeled assumption, not a finding.

**Scale of one large US platform (2025, company-reported, compiled in my research; verify before quoting):** about 3.2B orders a year and about $102B in order value, so roughly $32 per order. The Q4 figure includes an acquisition.

| If this share of orders is fully refunded for a handoff failure | Annual refund cost (orders × ~$32) |
|---|---|
| 0.1% | ~$100M |
| 0.25% | ~$255M |
| 0.5% | ~$510M |

What the table leaves out: support contacts, delivery partner time, redelivery and churn. What it overcounts: not every handoff failure is one a call could have prevented. I'd treat the realistic addressable share as a fraction of these figures, to be measured in a pilot, which is why Section 9 starts with the metrics that would tell us.

Do not use the widely quoted $103B figure: it is fraudulent returns across all retail, not delivery apps.

## 7. Proposed solution and principles

1. **Call early.** After pickup, not at the door.
2. **Call only when it's worth it.** Explainable rules score each order and choose call, text or nothing. Every decision lists its reasons.
3. **Ask only what's needed.** One question for the known issue, a one-sentence read-back, and the answer saved mid-call through a validated tool.
4. **Fail toward the delivery partner.** The fallback depends on why the call failed, and the delivery partner always ends up with something to act on.
5. **Respect the customer.** Say it's automated, refuse address changes by phone, never read out the full address, offer a text, and cap calls per order.

How it works in detail: [README](../README.md).

## 8. Requirements

**Must have (built)**
- Rules decide call / text / none after pickup, with reasons and live-tunable weights; alcohol always forces a call.
- The agent calls, asks the needed question, confirms back, and saves the decision through a tool call while the call is live. The backend rejects invalid saves (for example, alcohol saved as "leave at door").
- The delivery partner's screen shows Handoff confirmed before arrival.
- Fallback by outcome: no answer or busy gets a text and one retry; declined, voicemail or hang-up gets a text only; a text reply or the delivery partner tapping Arrive cancels pending retries. Hard cap of 3 calls per order.
- Guardrails: automated disclosure, no address changes, authenticated webhooks.

**Should have (not yet built)**
- A voicemail fallback in the prompt (observed failure; fix planned).
- Real SMS (texts are mocked in the demo) and a tested phone mode.

**Out of scope**
- Changing the delivery address, taking payment, or any customer service beyond the handoff.
- Calling anyone without their consent.

## 9. Success metrics

Two splits apply to every metric:

- **Input metrics** are what the team can steer directly and that move first: rule behavior, agent behavior, call volume. **Output metrics** are the results those inputs are meant to produce.
- **Where measured:** *Demo* means the ops screen or the Simulations suite already reports it. *Pilot* means it needs real orders and is not measurable today.

### 9.1 Model quality: does the agent do the job correctly?

| Metric | Definition | Type | Where |
|---|---|---|---|
| Simulation pass rate | Share of scripted scenarios the agent passes (chat and voice), before and after each prompt change | Input | Demo |
| Valid-save rate | Share of confirmed calls whose saved fields match what the customer said, cross-checked against the database | Output | Demo |
| Guardrail adherence | Share of runs where the agent refuses address changes, never leaves alcohol unattended, and says it's automated | Output | Demo |
| Median response latency | Time from customer finishing to the agent's reply; limit 1,500 ms | Input | Demo |
| Unneeded questions per call | Questions asked that the known issue didn't require | Input | Planned |
| Voicemail handled | Share of voicemail calls where the agent leaves one short message and ends within about 10 s | Output | Demo (currently failing) |

### 9.2 Product quality: does the whole flow resolve the handoff?

| Metric | Definition | Type | Where |
|---|---|---|---|
| Call-worthy precision | Share of calls placed where the issue was real (the answer changed what the delivery partner would have done) | Input | Pilot |
| Median call duration | Seconds per answered call; target 45 s median, 90 s hard cap | Input | Demo |
| Resolution rate | Share of calls ending in a confirmed handoff | Output | Demo |
| Resolved before arrival | Share of confirmed handoffs written before the delivery partner arrived | Output | Demo |
| Fallback rate | Share of calls ending in text or unconfirmed | Output | Demo |
| Unconfirmed-at-arrival rate | Share of call-worthy orders where the delivery partner arrives with no confirmed answer | Output | Demo |

### 9.3 Product engagement: do customers and delivery partners use it?

| Metric | Definition | Type | Where |
|---|---|---|---|
| Call-worthy rate | Share of picked-up orders the rules marked `call` (controls call volume and cost) | Input | Demo |
| Call answer rate | Share of calls the customer picks up | Output | Demo (simulated), Pilot |
| Resolved by channel | Share confirmed on call 1, call 2, by text reply, at the arrival stall, or never | Output | Demo |
| Text reply rate | Share of fallback texts the customer answers | Output | Pilot |
| Opt-out rate | Share of customers who opt out of calls after getting one | Output | Pilot |
| Delivery partner use of the confirmed answer | Share of confirmed handoffs the delivery partner follows | Output | Pilot |

### 9.4 Business: does the platform win?

| Metric | Definition | Type | Where |
|---|---|---|---|
| Cost per call | Voice, model and telephony cost for each call placed | Input | Pilot |
| Failed-handoff refund rate | Refunds for handoff failures as a share of orders (the Section 6 variable) | Output | Pilot |
| Support contacts per 1,000 orders | Handoff-related contacts | Output | Pilot |
| Wait time at the door | Minutes a delivery partner waits at the address | Output | Pilot |
| Alcohol return rate | Alcohol orders returned because the customer was unavailable | Output | Pilot |
| Net value per call | Refunds, support and wait cost avoided, minus cost per call | Output | Pilot |

**Reading the tables.** The model-quality and product-quality inputs are the levers I tune in the build. The business outputs are why anyone would pay for it. A pilot would run these against a holdout of similar orders that get no call, since without a control group refund changes can't be attributed to the agent.

## 10. Risks and open questions

| Risk | Note |
|---|---|
| Consent | Real deployments need explicit customer consent for automated calls (for example TCPA in the US). The demo only calls numbers I own. |
| Sizing is an assumption | The refund share is unknown; a pilot is the only way to measure it. |
| Source quality | Many statistics come from vendors selling a fix, so they are directional. |
| No real-call data | Phone mode isn't tested end to end, so answer rates, declines and voicemail behavior on real networks are unknown. |
| Declines aren't observable | Vapi has no "declined" outcome; they likely appear as voicemail or busy. The policy fails safe (at worst one extra call). |
| Voicemail | Detection did not trigger in voice simulation and the agent questioned a mailbox for about 60 s. A prompt fallback is planned. |
| Over-calling | Calls to customers who don't need one cost money and goodwill. The rules and the call-worthy precision metric exist to control this. |

## 11. Beyond delivery

The engine is a time-boxed decision call: a trigger, variables, one decision schema, a time window and a fallback. Delivery handoff is one template. Grocery substitutions (approve a replacement while the shopper is in the aisle) and waitlist slots (offer an earlier slot before someone else takes it) use the same pieces. See the [one-pager](one-pager.md).

## 12. Sources and caveats

| Finding | Source type | Caveat |
|---|---|---|
| 72% of drivers take 4+ minutes to find the drop-off point | Mapping-company survey (2020, n=219) | Mostly parcel, not food delivery |
| Apartment door search up to 30 minutes | Press reporting via a university freight lab | Anecdotal range |
| ~75% of drivers need customer communication; 59% phone | Caller-ID vendor survey | Vendor interest; food-delivery specific |
| Address issues cause up to one-third of failed deliveries | Parcel carrier | Parcel, not food |
| Wrong order 37%, cold food 36%, directions 33%, not arriving 26%; 93% want fix in 10 min, 80% prefer a call | Caller-ID vendor survey | Vendor interest |
| 8% first-attempt failure, $17.20 per failed delivery | Last-mile vendor | Parcel benchmark |
| Gig workers ~4× as likely to use apps while driving | IIHS (n=2,013) | Strongest source; US licensed drivers |
| Riders 2.49× likelier to use a phone while moving | Observational study, Malaysia | Motorcycle riders, different context |
| 40% found app distracting | UCL study of UK gig couriers (2018) | Older, UK |
| Brisbane counterpoint | University study | Bicycle riders only |
| Unavailable-customer flow, alcohol policy, completion rate | Platform help pages and delivery partner reports | Policies change; one platform's |
| Restaurants: 70.2% say missing items or ignored instructions are common | Survey; original source to be confirmed | Confirm before quoting |
| Who pays for failed orders | Trade press and a platform's merchant guide | General practice, not universal |
| Refund abuse 48% of fraud; chargebacks +31% | Fraud-prevention vendors | Vendor interest |
| ~3.2B orders, ~$102B order value, ~$32 per order (2025) | Company-reported, compiled in my research | Verify against filings; includes an acquisition in Q4 |
| Refund share of 0.1–0.5% | My assumption | No public data |
