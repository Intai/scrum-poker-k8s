# Product Vision

## What Scrum Poker is trying to be

Scrum Poker is the planning-poker tool a team spins up once and never has to think about again. A URL that survives sprints. A room that survives reconnects. A ritual that rewards paying attention instead of punishing people who missed the first minute.

The product is not "an estimation tool". Estimation is the excuse; the real output is a shared read on how confident the team is in the number. The betting layer — consensus, exact, over/under — is the thing that turns a vote into a conversation. That is what the product is trying to be the best in the world at.

## North star

**A persistent, real-time planning-poker room where voting and betting together produce a calibrated team estimate, with zero setup friction for facilitators and zero re-orientation cost for late joiners.**

Three words do load-bearing work in that sentence:

- **Persistent.** The room's UUID-based URL is stable across sprints. Rooms live until they've been untouched for 3 months — long enough to survive holidays, sabbaticals, and project pauses — and activity means any participant connecting, not just voting. The leaderboard survives reload, though it has a shorter horizon than the room itself (see principle 5). Teams should be able to hit the URL once, let the browser remember it, and never have to think about it again — visiting the home page lands them back in the team's room.
- **Calibrated.** Votes alone answer "what do we think?" Bets add "how sure are we?" The leaderboard makes that pay off across rounds rather than a single story.
- **Zero re-orientation cost.** A late joiner sees results immediately on arrival, even mid-round. The product's future depends on taking that further: the second a user hits the URL, they should know what state the room is in. Under the UUID-in-URL model this gets sharper — the URL is the join credential, so hitting it lands a user already in the room. The UI only has to answer "what is happening right now?" and "am I in the right room?" (the room's name answers the second). For return visitors the cost drops further still: the browser remembers the participant's identity in each room, so there is no name prompt to navigate and the first render is already the room mid-flight.

## Design principles

Each principle below is a design commitment the product makes from day one. They are not aspirational — they are non-negotiables for the build, and any feature that violates one is wrong by definition rather than by taste.

### 1. Late joiners are first-class citizens

Scrum Poker does not penalise the person who joined the meeting three minutes late. The share URL carries the room's UUID, so clicking the link deep-links straight into the room — no code to type, no Join form to fill in, no case-sensitivity trap. The room's human-readable name is shown prominently on arrival so teammates can confirm they landed in the right place. Mid-round joiners see current results. This is a core principle, not an edge case. Every future feature should be checked against the question: does this still work for someone who just arrived?

For return visitors the browser carries the participant's identity, so the name prompt is a first-visit-to-this-room surface only, not a per-session tax. This does not dilute the principle: the URL is still the join credential, and local storage is a convenience layer above it, not a replacement. A first-time visitor on a fresh browser is still the first-class case the principle is written for — everything else is the same flow with one fewer form field.

**Implication.** Onboarding flows cannot assume "you were here when the round started." State has to be self-describing. New UI must degrade gracefully for someone who skips the first half of it. Equally, the first-visit path must not be degraded by optimisations aimed at return visitors — if the name prompt looks different, or the URL behaves differently, on a fresh browser versus one with stored identity, the fresh-browser case is the one that has to feel right.

**Implication (solo rooms are first-class too — but not at reveal).** A room with one present participant is a valid state, not an error. On initial solo arrival, or after a Reset leaves only one participant behind, the voting surface is replaced by a **"Waiting for teammates"** panel that surfaces the room name, the share URL with one-click copy, the participant list, and any preserved leaderboard. Name edit and Leave Room remain available. Auto-reveal and manual Reveal are suppressed while solo — a one-voter reveal is not the event the product is built around. This gate is deliberately *between-rounds only*: if a multi-participant round is already in progress and everyone except one participant leaves, the round resolves normally per Principle 2 (leavers' committed vote/bet stay counted, the sole remainder sees the reveal), and the waiting state only appears after the next Reset. Mid-round interruption would intrude on Principle 2's reveal-is-an-event rule; between-rounds gating keeps both principles intact.

### 2. Reveal is an event, not a state transition

When every vote and every bet is in, the reveal auto-triggers. A participant leaving mid-round also triggers auto-reveal, so the room is never stranded waiting on someone who has gone: the trigger is "every *present* participant has voted and bet," and a leave reduces the present set. "Leave" here means a deliberate exit — the participant's own "Leave Room" action, or another participant using Disconnect Others. A silent network disconnect does **not** shrink the present set during the 5-minute grace window: a transient wifi blip must not be able to auto-reveal the round behind the dropped participant's back. If the team wants to proceed before the grace expires, someone uses Disconnect Others (Principle 3's shared control) to make the exit explicit — and that explicit disconnect is what shrinks the set and fires auto-reveal. The reveal always happens — including on ties and split votes. A manual Reveal button is available as a shared override for the case where the team wants to proceed before auto-reveal conditions are met (someone AFK who hasn't been Disconnect-Othered yet, for example); it is not facilitator-gated, and clicking it while any present participant hasn't voted or bet opens the early-reveal confirm that names the holdouts and teaches the mechanic (see Journey A F-A1). Once reveal has fired — by auto-reveal or by explicit Reveal-click — the button is hidden for the rest of the discussion window. It has no job there: holdouts are the only reason to manual-reveal, and by definition there are none post-reveal. The button reappears when the next round's voting phase begins. Layered on top, the celebration — 25–40 confetti particles, respecting `prefers-reduced-motion` — fires *only when the team reached unanimous consensus* (every vote identical). This is one of the few moments in an estimation session where something actually happens, and it is deliberately rationed: the product celebrates the outcome it exists to produce (calibrated agreement), not the mere act of submitting.

**Implication (reveal).** Do not bury the reveal in a modal, require a click, or delay it. A reveal that surfaces disagreement is still the event — the team needs to see the split to talk about it.

**Implication (reset is a post-reveal boundary).** Reset is the action that finalises a round — the provisional leaderboard locks in, bets resolve against the final post-discussion vote, votes clear, the next story starts. It therefore only exists *after* reveal. Pre-reveal there is nothing to finalise (votes and bets are freely editable by their owners), so the Reset button is simply absent. This closes the accidental-pre-reveal-reset case by construction: you can't lose work that hasn't been committed yet. Post-reveal, Reset carries a short confirm that names the outcome being committed ("Team agreed on 5" / "Leading vote was 5" / "Tied between 5 and 8") so the team sees what will be locked in before it is.

**Implication (discussion loop).** Reveal opens a discussion window, not a dead end. On the reveal screen each participant can change their vote by selecting the teammate(s) who persuaded them, and the round re-evaluates live. Consensus can be reached post-reveal; when it is, the vote locks and bets resolve against the final value. The leaderboard shown during this window is provisional — the round only finalises when any participant clicks Reset. This is a first-class mechanic of the product, not a feature bolt-on: the betting layer's payoff depends on teams actually converging, and the persuaded-by dropdown is how convergence becomes a visible social act rather than a silent number swap.

**Implication (bets lock on reveal).** Stakes and bet types are fixed at the moment reveal fires — a participant cannot re-stake or change bet type during the discussion window, even if their own vote changes via the persuaded-by dropdown. Payouts recompute live against the latest vote state, so the provisional leaderboard shifts as votes shift, but the stakes themselves do not move. This preserves the meaning of the bet (a pre-discussion conviction) while letting the leaderboard reflect where the team actually lands.

**Implication (celebration).** Do not dilute the celebration by firing it on non-consensus outcomes. Particles are a reward, not a transition animation. If a feature adds a celebration on "everyone submitted" or "round ended," it is probably wrong — it trains the team to stop caring when real consensus lands.

### 3. State is shared, not forked

Every client sees the same room. Votes sync live. Bets can be overwritten before reveal. Slow networks (500ms+ latency) are handled without breaking the experience. There is no "my view" and "your view" — there is the room.

**Implication.** Avoid UI patterns that produce stale local state (collapsed side panels that diverge, optimistic bets that don't reconcile, offline modes that desync). If a feature introduces local state that the server does not know about, it is probably wrong. Locally-stored room and participant UUIDs are not an exception to this — they are pointers to server-authoritative state, not a cached divergent copy. They tell the browser *where* to reconnect and *as whom*, but never override what the server says about votes, bets, or leaderboard standing.

**Implication (shared controls, not facilitator-gated).** Controls that act on the room act for everyone. "Disconnect Others" — the action that removes a dropped participant so the round can proceed without waiting out their grace window — is available to every participant, not just the facilitator. A facilitator mode that hides this kind of control from the rest of the team would fork the room into two views (the one who can act, the ones who can only watch), which is exactly what this principle rules out. The only controls that are legitimately scoped are ones where scoping *is* the shared state (a participant editing their own name, overwriting their own bet). Disconnect Others acts on *other* participants only — self-disconnect is the explicit "Leave Room" action (clears the home-page auto-redirect pointer for the room but preserves the participant UUID, so a later share-link rejoin restores the same seat and wallet — see Principle 4). Reset (the post-reveal round-conclusion action) follows the same rule: any present participant can click it, guarded by the outcome-naming confirm rather than by role. No product-level rate limit sits on top of Disconnect Others or Reset: gating them would contradict this principle, and misuse is a social problem the team handles socially. When a participant is disconnected by someone else, they see "You were disconnected by {name}" rather than a generic "connection lost" — transparent and accountable is kinder than opaque. Disconnect Others is available in every room phase — voting, betting, reveal, discussion, idle between rounds. There is no phase-gating; the confirm dialog naming the target participant is the guard. Disconnecting someone during the post-reveal discussion loop shrinks the present set and may trigger consensus-lock if the remaining present participants already agreed — this is the mechanic working as specified (consensus among the present is consensus), not an exploit to patch.

**Implication (room configuration is shared too).** The room's voting system is room state, not per-user preference. It is chosen at creation, mutable between rounds, and blocked mid-round. A change broadcasts to every client so the next round starts from a single shared card set — there is no version of the room where some participants see Fibonacci and others see T-shirt. Past rounds' leaderboard entries are already-resolved numbers and do not need reconciliation when the system changes; future rounds resolve against the new card set.

The built-in card sets are:

- **Fibonacci**: `0, 1, 2, 3, 5, 8, 13, 21, 40, 100`
- **Powers** (of 2): `0, 1, 2, 4, 8, 16, 32, 64`
- **Linear**: `1, 2, 3, 4, 5, 6, 7, 8, 9, 10`
- **T-shirt**: `XS, S, M, L, XL` — ordinal, with implicit ranks `XS < S < M < L < XL`
- **Custom**: a user-supplied ordered list of numeric values

Over/under bets rely on **ordered comparison**, not strictly numeric. Built-in decks define their own order (numeric decks by value, T-shirt by rank); custom decks must be numeric so their order is unambiguous. There are no special cards (`?`, `☕`, `∞`): a participant who is unsure simply doesn't vote, and Principle 2's present-set mechanic handles "not yet voted" already.

**Implication (room name is room state too).** The room's human-readable name is room state, following the same shared-not-forked rule. Constraints: 1–60 characters, any printable unicode (emoji included), not unique across rooms (the UUID is the identity; the name is a label). Unlike the voting system, the name is *always* editable — by any participant, at any time, with no mid-round block. It carries no round mechanics; changing it mid-vote has no effect on votes, bets, or the leaderboard.

### 4. Leaving is cheap, rejoining is cheaper

Rooms live until they've been untouched for 3 months — long enough to survive holidays, project pauses, and multi-sprint gaps. Scores survive reload. Disconnect doesn't kill the session. A user should feel safe closing the tab, switching networks, or walking out of the meeting mid-round.

Two grace windows work together. The long one — 3 months of room inactivity before server-side cleanup — is the room's lifetime. The short one — a 5-minute seat hold after any single disconnect — keeps a participant's seat, vote, bet, and leaderboard entry intact so a transient network blip does not register as a leave. During the short window the participant is still counted in the room's present set: only an explicit Leave Room (self) or Disconnect Others (by another participant) shrinks the present set and can trigger auto-reveal — a silent disconnect never does (Principle 2). The short window is deliberately silent: no countdown, no toast, no "you have 4:32 to return." Surfacing it would turn a forgiving mechanic into a stress clock. The long window is deliberately loud: when the room is actually gone, the next failed reconnect says so (see below).

The browser carries that promise forward between visits. Each browser holds a single participant UUID that identifies it across every room it ever joins, plus an auto-redirect pointer to the last room it was in. The UUID is the participant's identity; the auto-redirect pointer is the home-page convenience. Visiting the home page with an auto-redirect pointer set sends the user back into that room — no bookmark required, no URL to remember. Clicking a different share URL overwrites the auto-redirect pointer on successful join; if the join fails (the room has been cleaned up, the link is malformed), the previous pointer stays so the user isn't stranded. An explicit "leave room" action clears the auto-redirect pointer for that room but **does not** clear the UUID: a later visit to the share URL rejoins with the same identity, reclaiming the existing seat, wallet, and leaderboard entry. Server-side cleanup after 3 months of inactivity eventually invalidates the auto-redirect pointer too — the next failed reconnect clears it and shows a "this room was cleaned up" screen rather than a generic error. The UUID itself survives: it's still valid for any other room the browser joins.

Seat, wallet, and leaderboard entry are keyed by `(room, UUID)` — the UUID is global to the browser, but the balance and standing are per-room, so there is no cross-room economy. Display names are also per-room: a rename in the work team's room does not propagate to a side-project room, though the browser may pre-fill the name prompt with the last-used name as a convenience. Two devices = two UUIDs = two seats = two wallets; same device + cleared storage or private browsing = a new UUID and a fresh first-visit path. This is the single source of identity the rest of the principles rely on.

A direct consequence: two devices = two seats, by design. A user joining the same room from both a laptop and a phone — or from two browser profiles on the same machine — appears as two participants, with two votes, two wallets, and two leaderboard entries. This is not a bug to paper over. Fingerprint-merging the seats would require a server-side cross-device identity, which does not exist. If a real user wants a single seat across devices, the answer is to pick one device per session, not to teach the server to correlate them.

**Implication.** Any flow that makes a user feel they might lose progress is a regression. Confirmation dialogs on leave are fine; anxiety-inducing warnings are not. Do not warn people about data loss when data loss is not possible. Reconnecting after a tab close, network drop, or laptop sleep reclaims the existing seat using the stored participant UUID — vote, bet, skip-bet state, and leaderboard entry all reattach without a name re-entry. Private-browsing and cleared-cache cases land on the first-visit path (by definition, the browser forgot); the UI must handle that gracefully without implying data was lost server-side.

### 5. The leaderboard is a multi-round instrument

The leaderboard accumulates across rounds, but not across eras. Scores reset after 5 days of room inactivity — roughly a working week without a session. "Inactivity" uses the same definition as the 3-month room clock in Principle 4: any participant connecting resets it, not just voting. A tab-peek counts. The room's URL survives for 3 months; the leaderboard attached to it does not. That asymmetry is deliberate: the room is team infrastructure, the leaderboard is a weekly episode. A bad Monday shouldn't haunt the sprint, and a good Monday shouldn't calcify into a permanent hierarchy.

The 5-day reset also clears any in-flight round state. Wallets return to 100 coins, votes and bets clear, the next connect starts a fresh round. By construction there is no mid-round payout ambiguity — a 5-day-idle round is already stale, so there is nothing to resolve against the pre-reset wallets.

The dice emoji next to a participant means "has placed a bet this round" — a within-round progress signal, not a between-rounds readiness badge. It pairs with the voted-card indicator to tell the room at a glance who still has work to do before auto-reveal fires. This is how the product rewards attention over time, where "time" is measured in days, not months.

**Implication.** Single-round wins matter less than streaks within a week. Gamification should reinforce showing up and paying attention across a handful of sessions, not flashy one-round prizes or multi-month dynasties. Do not let the leaderboard feel like a ranking; let it feel like a diary the team writes fresh each week.

### 6. Accessibility is a correctness property, not a feature

WCAG compliance is a ship gate, not a roadmap item. There is no separate "accessibility backlog" — gaps are defects. Color-only status indicators are bugs. SVG icons without labels are bugs. Anything that moves must respect `prefers-reduced-motion` from the first build.

**Implication.** WCAG critical items belong in the Now column of the roadmap, not the Later column. A feature that ships with a color-only status indicator is not a feature that shipped.

## Betting mechanics

The betting layer is the product's differentiator, so its scoring model is a spec, not a principle. These numbers decide behaviour; a feature that contradicts them is wrong by definition.

Two vocabularies sit side by side here and are easy to conflate: a round has an **outcome shape** (consensus / leading vote / tie — describing how the votes landed) and each participant places a **bet type** (consensus / exact / over-under — describing what they predicted). "Consensus" appears in both and means the same thing; the other words don't overlap. Bets resolve by comparing the two.

The **leading vote** is the value with the highest vote count. If two or more values are tied at the top, there is no leading vote and the outcome shape is a tie. "Majority" is deliberately not used as a technical term — a leading vote may or may not be a true majority (>50%), and using "majority" for both cases has historically caused confusion on split rounds.

The unit of stake is a **coin**. Coins are deliberately distinct from *story points* (the thing being estimated) — the two must never be conflated in UI copy. Participants stake coins on bets; the leaderboard accumulates coins; a participant's current balance is their score.

**Wallet.** Each participant starts with **100 coins** on first join, and again after each 5-day leaderboard reset. Balance is per-participant-per-room — there is no cross-room economy. The wallet is keyed by the participant UUID (Principle 4), so **Leave Room does not clear the wallet**: a later rejoin from the same browser restores the previous balance. Only the 5-day inactivity cycle resets wallets.

**Stakes.** When placing a non-skip bet, the participant chooses a stake between **1 and max(1, min(50, current balance))** coins. The 50-coin per-bet cap keeps rounds competitive — a single lucky exact call can't balloon a balance beyond the field's reach. The `max(1, …)` floor carries the pity-stake rule (see below) so the bounds expression always has a valid range.

**Payouts.** On reveal — or rather on the final post-discussion vote, committed when any participant clicks Reset (Reset is a shared control per Principle 3, guarded by the outcome-naming confirm dialog rather than by role) — bets resolve against the round's outcome.

Bets resolve against the round's **final value**, defined by the outcome shape: on a **consensus** outcome the final value is the unanimous vote; on a **leading vote** outcome it is the single value with the highest vote count (e.g. `5` on a 4-of-6 round where `5` leads, or `8` on a 10-voter round split 3/3/4 where `8` leads with 4 votes); on a **tie** (two or more values share the top count, e.g. 3, 3, 5, 5, 8) there is no final value, and exact and over/under bets forfeit. Consensus bets resolve against the outcome shape itself (win on consensus, forfeit on leading-vote or tie outcomes) and do not depend on a final value.

- **Consensus bet** (bettor predicts the team will land on one unanimous value) pays **3x stake** if unanimous consensus is reached. Forfeits on a leading-vote or tie outcome.
- **Exact bet** (bettor predicts a specific final value) pays **5x stake** if the final value matches the predicted value. Forfeits on a tie outcome or on a non-matching leading vote. The higher multiplier reflects that an exact call is much harder than predicting mere agreement.
- **Over/under bet** (bettor predicts the final value will be above or below a chosen threshold) pays **2x stake** if the final value falls strictly on the chosen side of the threshold, using **ordered comparison** against the deck's order (numeric for Fibonacci/Powers/Linear/custom; ordinal rank for T-shirt). Forfeits on a tie outcome, on a leading value equal to the threshold, or on a leading value on the wrong side. Over and under are both strict inequalities — the threshold value itself is a loss for either direction. The threshold picker surfaces deck-native values (labels on T-shirt, numbers on numeric decks).
- **Skip-bet** stakes nothing, wins nothing, and is a first-class choice rather than an escape hatch.

Payouts are *added to* the wallet — a won 10-coin consensus bet returns 30 coins (the original stake plus 20 net), taking the balance net +20 relative to pre-stake. A lost stake is simply deducted.

**Bankruptcy pity stake.** If a participant's balance is 0, they can still place a bet — the stake is locked to **1 coin** and labelled as a pity bet in the UI. The 1 coin is not deducted from the wallet (there is nothing to deduct); it is a grant-at-resolution. On loss the wallet stays at 0. On win the payout is credited against the pity 1 at the normal multipliers — e.g. a won pity consensus bet credits 3 coins (3x × 1), a won pity exact bet credits 5 coins, a won pity over/under bet credits 2 coins (2x × 1). All payouts are integers by construction — no rounding rule needed. This keeps the participant in the game without papering over the scarcity: their balance stays at 0 until a pity win lifts them out, so the "I'm broke" state is visible rather than silently refilled.

**Leaderboard cadence.** The leaderboard is sorted by current balance. Balances reset to 100 every 5 days of room inactivity (same any-connect clock as Principle 5). The reset does not invalidate the room or its URL.

**What these numbers are not.** The payouts and caps are calibrated for interest, not realism: the exact/consensus/over-under spread and the 50-coin cap exist so the stake-and-type choice is non-trivial, not to model real-world odds. If a later balance calls for tweaking the multipliers or caps, the spec here updates; if a principle would need to change, the principle takes precedence.

## Non-goals

What Scrum Poker is **not** trying to be. Each of these is a plausible adjacent product and each would dilute the north star if pursued.

### Not a ticket tracker

The app edits story titles inline but does not manage backlogs, dependencies, or ticket status. Integrations with Jira/Linear are welcome at an import-the-title level. Two-way sync, backlog management, ticket fields — out of scope.

### Not a video/voice conferencing tool

The product does not host voice or video. Users are assumed to be on a separate call; we do not compete with that call.

### Not a retro/async tool

Planning poker is a synchronous ritual. The product's value is in the live shared moment. Threaded comments, async story discussions, sticky-note canvases — those are different products.

### Not an analytics platform

The leaderboard is accumulation, not analytics. We will not build burndown charts, velocity predictions, or "insights" dashboards. Export is fine; predicting a team's velocity from its betting patterns is not.

### Not a single-team product forever

"Persistent room per team" is a principle, not a limitation. Multi-room orgs and room-switching are in scope, and each room carries a human-readable name so teammates can identify it at a glance. What is out of scope: rooms that are not teams. The room name is a team identifier, not a channel label — no DMs, no casual "quick vote" rooms, no one-off names that imply the room won't survive the sprint.

### Not minimalist

Particles on reveal are intentional. The product has personality. We are not building a "calm" minimalist voting tool; there are other tools for teams that want that.

### Not free of the leaderboard

Teams have asked for "just the voting without the scores." That would be a different product. The betting layer and the leaderboard are the thing. Teams that don't want them should use a different tool.

## How the principles resolve conflict

When two principles point in different directions, the priority order is:

1. **Accessibility is a correctness property** (principle 6) — never trades away.
2. **State is shared, not forked** (principle 3) — consistency beats local convenience.
3. **Late joiners are first-class citizens** (principle 1) — self-describing UI beats context-dependent UI.
4. **Leaving is cheap, rejoining is cheaper** (principle 4).
5. **Reveal is an event** (principle 2).
6. **The leaderboard is a multi-round instrument** (principle 5).

Example conflict: a proposed feature would add a juicy reveal-moment celebration (principle 2) that relies on color alone to indicate the winning bet. Principle 6 vetoes it. Find a different signal.

Example conflict: a proposed onboarding tour would overlay the voting interface for first-time users, making mid-round joiners wait until they dismissed it. Principle 1 vetoes it. Late joiners get the room immediately; the tour is skippable and non-blocking.
