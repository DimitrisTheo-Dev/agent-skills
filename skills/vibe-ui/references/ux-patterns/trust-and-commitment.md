# Trust and commitment moments

Read this when a flow takes payment, identity or personal data, requests a device permission,
connects people who have not met, runs a sensitive check the person waits on, or manages a
subscription. The words for billing, permissions and deletion live in [interface
patterns](../ux-writing/interface-patterns.md). This reference covers the structure around them.

Confidence comes from evidence the person can see before committing: who is on the other side, what
it costs, what happens next and how to get out. Each pattern below needs a real mechanism behind it.
A badge, timeline or support link the product cannot back does more harm than leaving it out.

## Conditional patterns

| Situation | Consider | Useful condition | Prefer another structure when | Check the result |
| --- | --- | --- | --- | --- |
| People pay, meet or hand something to someone they do not know | Show the counterpart: name, photo, track record and a short line in their own words | Identity and history affect safety or quality | The product is anonymous by design, or showing the person would expose them | Before committing, can the person tell who is on the other side? Include a profile with no photo and no history |
| Identity affects safety | A verification mark with a plain account of what was checked | The product performs and maintains the check | The mark would imply a check that never happened | Inspect verified, pending, expired and failed states |
| An unfamiliar product asks for sign-in, payment or a bank connection | Providers the audience already uses: platform sign-in, wallet payment, an established payment or bank-link service | The stack and region support them | The provider requests more access than the task needs | Complete the flow with the provider declined or unavailable |
| A permission prompt appears at launch | Ask when the person starts the feature that needs it, after showing what it enables in the product's own interface | The product stays useful without the permission | The core function cannot work without it | Deny, reach the feature later and recover without reinstalling |
| The total changes late in checkout | Show the full price, fees included, at the first price the person sees | Fees are known in advance | Tax or delivery depends on later input: show an estimate and where it settles | Compare the first displayed price with the charged amount |
| A form collects personal data or creates an account | A short terms and privacy line beside the submitting action, linking both documents | The policies exist and apply | Nothing personal is submitted | Read the line at narrow width; both links open and return |
| A step creates a legal or financial obligation | Acknowledgment proportional to the risk: a consent checkbox, typed confirmation, or a code or biometric check before a transfer | The consequence is costly or hard to reverse | The action is routine and reversible: prefer undo and keep it fast | Repeat a routine action quickly and meet friction only at the costly one |
| A sensitive process runs out of sight: verification, background check, payout, delivery | A status view with the current step, expected time, what happens next and how the person will hear | The system knows the steps and rough durations | Durations are unknown: say so and offer a notification | Simulate a stalled, a failed and a completed step |
| Money, safety or access goes wrong | A route to a person (chat, phone or ticket) from the affected screen | Support exists and staffs that channel | Support is self-serve: link the specific help article and show the account state | Reach help from each failure state without searching |
| A new product has no reputation yet | Borrowed evidence: recognizable customers, partners or press | Permission to show them and the relationship is current | The evidence would be invented or stale | Every logo or quote traces to a source |

## Subscription cancellation

Products choose from five structures, in rising friction:

1. **Handoff:** one action that opens the platform's subscription settings. Store-billed
   subscriptions are managed there.
2. **Confirmation:** one screen that restates what ends and when.
3. **Exit question:** one optional question with common reasons.
4. **Alternative:** a pause, a cheaper plan or one offer matched to the stated reason.
5. **Stacked flow:** all of the above, with a buried entry point and repeated offers.

Default to a cancel entry the person can find in account or billing settings, one optional reason,
at most one alternative matched to that reason (a pause when the reason is temporary), and a
confirmation that states the end date, what stays available and what happens to their data. Keep
the cancel action visible on every step. The stacked flow can raise short-term retention while it
spends the trust built everywhere else. Consumer rules on cancellation vary by market, so check the
ones that apply before adding steps. Treat any retention figure as a hypothesis for this product
until it is measured.

## Progress and remembered moments

- Show progress toward a goal the person chose with real counts, such as "3 of 5 lessons". Effort
  tends to rise as people near a goal (Kivetz, Urminsky and Zheng, 2006). Step count still follows
  the task's dependencies.
- People judge an experience largely by its most intense moment and its end (Kahneman et al.,
  1993). Spend craft on the completion of the main task and on the worst friction point before
  polishing the middle steps.
- When a sensitive check finishes, name what was checked ("ID and selfie matched") and show the
  real steps while they run. Padding an instant check with invented work misrepresents the system.
- Emphasize one item in a group when one choice matters more, such as a recommended plan. Several
  emphasized items cancel each other out.

## Engagement mechanics

Streaks, variable rewards, social counts and endless feeds raise return visits. Use them when they
serve a goal the person set, such as practice or training. Give each session a natural end point,
let people pause a streak or hide counts without penalty, and keep reminders adjustable. Leave out
guilt copy and loss framing aimed at keeping someone in the product after they decided to stop.

## Check the flow

- Commit a payment, permission or identity step with a declined provider, a denied permission, a
  failed check and an unknown outcome.
- Cancel a subscription starting from the main navigation. Count the steps and confirm that the
  stated end date matches the billing rule.
- Reach a person or the specific help article from each failure state.

Sources and limits are in [sources](sources.md).
