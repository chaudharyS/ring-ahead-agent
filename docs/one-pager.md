# Ring Ahead Agent: one-pager

A Vapi voice agent that settles delivery drop-off details with the customer while the delivery partner is still driving. Demo platform: "Relay" (fictional). Code and demo: [README](../README.md). Market research, sizing and metrics: [PRD](prd.md).

## The problem

Drop-off questions (which building, what's the gate code, leave it or hand it over) surface when the delivery partner arrives. They're driving or standing at the door, texting a customer who isn't looking at their phone. The question is asked at the wrong time (arrival), by the wrong person (a driving delivery partner), through the wrong channel (a text nobody sees).

## The insight

The hard part isn't making the call. It's **deciding when a call is worth it** and **fixing the timing**: ask on the way, not at the door. A platform that calls every customer annoys most of them. One that calls nobody changes nothing. So the product is a decision rule first and a voice agent second.

## The rules

Explainable weights in `rules.yaml` (apartment with no unit +3, gated +3, past failed handoff +3, vague note +2, alcohol +2, clear leave-at-door house −4, and so on). Score ≥ 3 → call, 2 → text, ≤ 1 → nothing. Overrides run first: already confirmed → nothing, opted out of calls → text, alcohol → always call (an ID check needs a live handoff). Every decision lists its reasons, so ops can see why a customer got a call and tune the weights live.

## When the customer doesn't answer

The next step depends on *why* the call failed, and the delivery partner always ends up with something to act on: no answer or busy → text now plus one retry; declined, voicemail or hung up → text only; a text reply or the delivery partner tapping Arrive cancels any pending retry. Hard cap: 3 calls per order.

The retry gaps (75 s and 120 s) are a product decision, not an arbitrary backoff. With Allow Repeated Calls on, an iPhone lets a second call from the same number through Do Not Disturb if it arrives within 3 minutes, so the retry is timed to the customer's phone behavior.

## What testing showed

- **Chat Simulations: 27/27** (9 scenarios × 3 runs). The earlier 24/27 was a flawed test (the tester invented an address), not an agent fix, so I don't count it as improvement.
- **Voicemail is a real failure.** In voice simulation #10, Vapi's voicemail detection didn't trigger and the agent spent about 60 s asking a machine its checklist. Detection alone isn't enough: the prompt needs its own fallback (say one short message, end the call). I don't know whether detection runs over the simulation transport; only a real phone call can tell.
- **Repeat runs aren't customer variety.** On tightly scripted tests the tester repeated itself (test #02: 3 distinct lines in 6 runs), so three iterations mostly re-test the agent's randomness against the same customer. Better: 2–3 phrasing variants of each tricky test, run once each.
- **Speed.** Median response time was 972–1,261 ms on passing voice runs (limit 1,500 ms). Median call duration was 47.3 s against a 45 s target; the target is a median, with a 90 s hard cap.

## What the demo can't show yet

- **Declines aren't observable.** The demo has a Decline button, but Vapi's end reasons have no "declined". On real phones a decline likely appears as voicemail or busy (unverified, varies by carrier). The policy fails safe: at worst one extra call. Telling them apart needs real calls, perhaps classified by how long the ring lasted.
- **Texts are mocked.** Phone mode (real outbound calls) is built but not tested end to end.
- **Consent.** A real deployment needs explicit customer consent for automated calls (e.g. TCPA in the US). The demo only calls numbers I own.

## The platform pattern

The engine is a reusable **time-boxed decision call**: trigger, variables, one decision schema, a time window, a fallback if no answer. Delivery handoff is one template.

| | Delivery handoff (built) | Grocery substitution | Waitlist slot |
|---|---|---|---|
| Trigger | Picked up + rules say call | Item out of stock | Earlier slot opens |
| Decision | `submit_handoff_decision` | approve / alternative / refund | accept / decline |
| Window | Before arrival | While the picker is in the aisle | Until someone else takes it |
| No answer | Text → existing note | Saved preference → refund | Call next on the list |

## What I'd want natively in Vapi

These come from building this, and are proposals rather than claims about the roadmap:

1. **Decision gating before the call.** A rules layer deciding whether to call at all, with reasons and cost per call. Every Vapi customer with outbound calls has this problem.
2. **A richer outcome taxonomy.** Declined vs. no answer vs. voicemail vs. busy, so fallback policies can be built on facts instead of guesses.
3. **Voicemail handling that survives simulation.** Detection plus a configurable fallback script, testable in Simulations.
4. **Tester variety in Simulations.** Persona variants per scenario, so repeat runs test different customers, not the same one.
5. **Retry and fallback policy as configuration.** Gaps, caps and cancel-on-reply rules defined next to the assistant, not rebuilt in each customer's backend.
