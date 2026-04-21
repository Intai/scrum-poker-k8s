# Metrics

Outcome metrics mapped to the design principles in `product-vision.md`. Each metric tracks whether a principle is being served — not whether a feature is being used. Feature usage is not a signal; principle-violation is.

These are not vanity metrics. "Number of rooms created" is uninteresting; "percentage of rounds that complete" is a signal of whether the product is actually working.

The set is deliberately small — one targeted metric per measurable principle. Adding a metric per feature produces dashboards nobody acts on; the discipline is to instrument the principle, not the affordance. When a principle is served by architecture rather than user behaviour (Principle 3) it carries no metric, and that is correct.

A quick vocabulary note, because the two words are easy to conflate. **Room** = the persistent team artifact (UUID-addressed, lives up to 3 months of inactivity). **Session** = one participant's WebSocket connection window, from connect to disconnect/leave. One room can see many sessions; one session belongs to exactly one room. Metrics use the two words precisely: per-connection behaviour says "session"; per-room behaviour says "room".

---

## Metric 1 — Round completion rate

- **What it measures.** Percentage of rounds that reach auto-reveal (all present participants voted + all bet or skipped) rather than being ended by a click on the Reveal button.
- **Why it matters.** Principle 2 (reveal is an event, not a state transition). A low rate signals the auto-reveal mechanic is being bypassed — by frustration (someone hits Reveal because the room has stalled) or confusion (participants do not realise they have to bet). Reset is a post-reveal action and sits on a different axis; this metric does not track it.
- **Instrumentation.** For each round, log: round started (prior round's Reset fired, or the room's first voting phase began after the solo-room gate cleared), and either `round:auto-revealed` or `round:manual-revealed`. Rate = auto-revealed / started.
- **Target.** 85%+. Below 70% indicates the betting layer is a friction point, not a feature.
- **Serves.** Principle 2.

---

## Metric 2 — Bet participation percentage

- **What it measures.** Of all participants present at vote time, percentage who place a non-skip bet in that round.
- **Why it matters.** The betting layer is the product's differentiator (see "Betting mechanics" in `product-vision.md`). If participation is low, the feature is a toy. Principle 5 (leaderboard is a multi-round instrument) depends on people actually betting.
- **Instrumentation.** Per round, count: participants present at vote time, bets placed (non-skip), bets skipped. Participation = placed / present.
- **Target.** 70%+ sustained. Below 50% suggests the feature is perceived as optional noise. Skips are legitimate (`product-vision.md` treats skip-bet as "a first-class choice"), so the target is not 100%.
- **Serves.** Principle 5; the product's differentiator.

---

## Metric 3 — Reconnect success rate

- **What it measures.** Of WebSocket disconnections that occur mid-session for non-intentional reasons (tab close, laptop sleep, network drop, browser crash, idle timeout), percentage where the participant rejoins the same room within 5 minutes with state intact. Explicit Leave Room and Disconnect Others are deliberate social exits and excluded — counting them would pollute the signal.
- **Why it matters.** Principle 4 (leaving is cheap, rejoining is cheaper) is load-bearing for remote teams, mobile users, and anyone on flaky wifi.
- **Instrumentation.** Log `socket:disconnect-unplanned` and `socket:reconnect` with session + user + timestamp. Join server-side: did the user rejoin within 5 minutes with vote/bet state intact?
- **Target.** 95%+. Flag below 85% as a system health issue.
- **Serves.** Principle 4.

---

## Metric 4 — Mid-round join completion rate

- **What it measures.** Of users who join via a share link while a round is in progress (voting, betting, or revealing phase), percentage who submit a vote in the **next round** that opens after their join.
- **Why it matters.** Principle 1 in its sharpest form. If a mid-round joiner never votes in the round they had a chance to participate in, they were parachuted into the room and bounced off.
- **Instrumentation.** For each `participant:joined` event with mid-round state, identify the next round whose voting phase opens while that participant is still present in the room. Did they submit a vote in that round? If yes, counted as completed. Joiners who leave before the next round opens are excluded from the denominator (they never had the opportunity).
- **Target.** 90%+. A user who joins and never votes in the next available round is essentially lost.
- **Serves.** Principle 1; Lin persona; Journey B.

---

## Metric 5 — WCAG pass rate (automated)

- **What it measures.** Percentage of axe-core rules passing across the primary screens (home, room page in voting state, room page in reveal state, betting modal).
- **Why it matters.** Principle 6 (accessibility is correctness). Every gap is a defect, not tolerated debt.
- **Instrumentation.** Automated axe-core run in CI. Snapshot results weekly; expose as a trend chart.
- **Target.** 100% on WCAG 2.1 AA rules. Critical violations must reach 0 before anything else is "done".
- **Caveat.** Automated tools catch roughly 30–50% of accessibility issues. 100% here does not mean the product is accessible — pair with manual audit cadence.
- **Serves.** Principle 6.

---

## Explicitly not tracked

The discipline of this doc is to instrument principles, not features. The following are committed product behaviours that intentionally generate no metric — tracking them would produce numbers nobody acts on.

- **Time to first vote.** Setup-funnel timing. The principle it serves (1) is already covered by mid-round join completion, which measures the outcome rather than the funnel.
- **Post-reset return rate.** Whether teams return through a 5-day leaderboard reset is a question better answered by qualitative review than a weekly chart — and it cannot be cleanly measured without conflating the reset-trigger connection with the return signal.
- **Reduced-motion usage.** A discovery question, not a target. Sample it once to calibrate motion-design assumptions, don't dashboard it.
- **Story-title edits, voting-system changes, Leave Room usage, notification dismissal, room-persistence reopens, participant-count distributions, skip-bet-by-round-index.** Quality-of-life affordances and feature-usage curves. If any is suspected of being broken or misused, investigate via support and qualitative feedback rather than adding instrumentation.

The rule of thumb: if a number moves and no one knows what action to take, the number should not exist.

---

## Observational guardrails

Some movements indicate something is wrong even when the target metric improves. Watch for:

- **Bet participation climbs but round completion rate drops.** Betting feels mandatory but the flow has gotten harder; suspect the inline bet legend or modal copy.
- **Reconnect success rate at 100% but mid-round join completion flat.** The system is resilient but orientation affordances haven't landed; suspect the room-header context strip or arrival confirmation.
- **WCAG pass rate at 100% but manual audit fails.** Automated tools cleared the floor without raising the ceiling; invest in manual audits.

---

## What success looks like

| Principle | Metric | Target |
|---|---|---|
| 1. Late joiners first-class | Mid-round join completion | 90%+ |
| 2. Reveal is an event | Round completion rate | 85%+ |
| 3. State is shared | (no metric; enforced by architecture) | served by audit |
| 4. Leaving cheap, rejoining cheaper | Reconnect success rate | 95%+ |
| 5. Leaderboard is multi-round | Bet participation % | 70%+ |
| 6. Accessibility is correctness | WCAG pass rate | 100% automated + manual audit pass |

Principle 3 and the manual half of Principle 6 are verified by audit, not metric. That is by design — not every principle is a behaviour you can count.

---

## Review cadence

- **Weekly.** WCAG pass rate, reconnect success rate.
- **Sprint.** Round completion rate, bet participation, mid-round join completion.
- **Quarterly.** Roadmap delta — what shipped, what moved, what didn't.
