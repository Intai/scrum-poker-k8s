# Personas

Four personas, each grounded in the flows and failure modes of the planning-poker ritual. These are not marketing archetypes — each is defined by the flows they exercise and the frictions they encounter. When a design decision creates friction for one of them, the corresponding goal or frustration below tells you where that friction lives.

The four:

1. **Priya the Facilitator** — creates rooms, runs planning sessions, needs speed and control.
2. **Marcus the Engaged Player** — drives bets and cares about the leaderboard; the reason the betting layer exists.
3. **Lin the Casual Joiner** — arrives via a share link, often mid-round, needs to orient fast.
4. **Dev the Accessibility-dependent Participant** — screen reader user, reduced-motion user, or keyboard-only user; stresses the WCAG surface area.

---

## 1. Priya the Facilitator

### Context

Engineering manager, tech lead, or senior product manager on a team of 5–9. Runs planning every sprint, has been doing so for years. Switches between Jira, the team's video call, and the voting tool. Has a list of stories to get through and a clock.

She is the person who creates the room. She is also the person who notices that one teammate has been silent for five minutes. The tool that makes her meeting shorter wins.

### Goals

- Get the room started in under 10 seconds from hitting the URL.
- Bounce back into the team's room next sprint without thinking — visiting `/` lands her in the room the browser remembers, with no re-entry of her name, no URL-hunting in Slack, and no bookmark required (Principle 4 in `product-vision.md`).
- Move through stories quickly without losing the team's attention.
- Make sure everyone has voted before reveal.
- Edit the story title inline as she moves to the next ticket.
- Paste story titles directly from Jira — both keyboard shortcut and context-menu paste must work on the inline title field.
- Reset for the next round without ceremony.
- Know that if someone leaves mid-round the round will auto-reveal, so she is never stranded waiting on a dropped participant.
- Explicitly remove a dropped participant via Disconnect Others when the team wants to proceed before the 5-minute grace expires — available to her as a participant, not as a facilitator role (Principle 3 in `product-vision.md`), and equally available to anyone else in the room who notices first.
- Change the voting system after creation if the team picked wrong or needs shift — between rounds, no ceremony.

### Frustrations

- Room creation that demands too much up front. She does not want to pick a voting system every time — the form supports Fibonacci, T-shirt, Linear, Powers, and custom, and Priya just wants her team's usual defaulted in.
- People joining mid-round and derailing the conversation to ask "what's going on?" The share link and mid-round join flows try to address this, but the orientation given to the joiner can be thin.
- Accidentally finalising a round post-reveal before the discussion has landed — she clicks Reset thinking it's "clear the board" but it's also "lock in the leaderboard" (pre-reveal Reset does not exist under the current model, so the old "cat walks across the keyboard mid-vote" case is closed by construction; the remaining risk is committing provisional state the team was still debating).
- Accidentally revealing before the team has finished voting or betting. Auto-reveal is the happy path, and the early-reveal confirm (see design opportunities below) catches the misclick — but until that dialog is internalised she still hesitates over the Reveal button.

### Design opportunities her journey surfaces

- Reset confirmation that does not slow her down but catches accidental clicks.
- Early-reveal confirmation: a short, specific confirm dialog when Reveal is clicked while anyone present hasn't voted or bet — names the holdouts and tells her auto-reveal will fire once everyone has bet, so the dialog guards the mistake and teaches the mechanic in the same moment. Does not appear once auto-reveal conditions are met.
- Faster "next story" transition.

### Anti-goals for Priya

- She does not want a "facilitator mode" that hides controls from participants. The room is shared state (Principle 3).
- She does not want an onboarding wizard every time she creates a room. She has done this 200 times.
- She does not want a room-history picker on `/`. One remembered room is enough; creating a new room deliberately overwrites the old one in her browser, and that is the whole mental model. If her team ever does need multiple rooms at once, tabs and bookmarks are the answer — not a home-page list.

---

## 2. Marcus the Engaged Player

### Context

Senior engineer or staff engineer on a team that has been using Scrum Poker for a few sprints. He likes the betting layer. He checks the leaderboard between rounds. He jokes about it in standup. He is the reason the feature exists.

Marcus is not the majority of users. He is the user who turns the tool from "voting utility" into "ritual." If the product loses him, the betting layer is dead.

### Goals

- Vote fast, then bet thoughtfully. The betting modal appearing after vote submission matches his mental model.
- Pick the bet type that fits his read — consensus if he thinks the team is aligned, exact if he's sure of a number, over/under if he thinks someone is off.
- See the dice emoji next to teammates who have placed bets. This is his primary signal that the round is progressing.
- Win. Then see the win persist through reload and across the week — but not forever. Scores are scoped to a working week and reset every 5 days (Principle 5 in `product-vision.md`), so Marcus plays for weekly standing, not an all-time dynasty.
- Overwrite a bet when he changes his mind before reveal.
- Close the tab between rounds and come back to the same seat. Coffee run, a quick sync on another call, a browser crash — reopening the browser and hitting `/` lands him in the room with his vote, bet, skip-bet state, and leaderboard entry intact. The stored participant UUID is how; he does not need to know the mechanism, just that nothing was lost.

### Frustrations

- The reveal moment is good (particles) but it is the same every time. There is no signal for a streak, a big win, or a comeback.
- "Ready to bet on next story" status communicates state but not urgency. He cannot tell at a glance whether his teammates are between rounds or disengaged.
- The skip-bet button exists but its visual weight reads as a shrug — it sits alongside the bet-type choices without signalling that "sitting this one out" is a first-class decision rather than a secondary escape hatch.
- Many-participant rounds (teams at the upper end of ~5–9) work, but the UI for interpreting that many bets on a single round is not strong.

### Design opportunities his journey surfaces

- Streaks and round-over-round feedback.
- Leaderboard views that respect the 5-day reset clock (≈ a working week): current period, previous period, period-over-period trend. "Week" is how teams think about the cadence, but the underlying clock is any-connect 5-day inactivity per Principle 5, not Mon–Fri — the label should track the clock, not the calendar. Season and all-time views are out of scope per Principle 5 (no multi-month dynasties).
- Differentiated reveal moments for big *bet* wins vs routine rounds — layered on bet outcomes, distinct from the consensus-only particle celebration gated by Principle 2.
- Clearer skip-bet affordance.
- Bet history (what he bet last round, what happened).

### Anti-goals for Marcus

- He does not want the leaderboard to become cringe. Avoid "achievements" that feel corporate. Team-rituals beat individual badges.
- He does not want betting to feel like gambling. This is a calibration game, not a casino.

---

## 3. Lin the Casual Joiner

### Context

Product designer, QA engineer, or junior engineer who is on the team but not the person who set up the room. Gets the share link in Slack five minutes after planning has started. Clicks it, lands on the app, has to figure out what state things are in while the team is mid-discussion.

Lin is the person the product's "late joiners are first-class citizens" principle is written for. If she has to ask "where are we?" out loud, the product has failed her.

### Goals

- Click the share URL and land directly in the room — no code to type, no Join form to fill in, no case-sensitivity trap. The share URL carries the room's UUID, so the click is the join (Principle 1 in `product-vision.md`).
- See the room's human-readable name prominently on arrival so she can confirm at a glance she's in her team's room, not a stale tab from last sprint's room or a colleague's room she was copied into by mistake.
- Type her name once, ever, in this room. The browser holds a single participant UUID across all rooms it joins (the server keys her seat and wallet per-room), so once she's named herself here the name prompt never reappears for this room — the next share-link click, the next `/` visit, and the next tab-close-and-reopen all skip it and land her straight in the current state (in well under three seconds).
- Never have to hunt for the share URL again. Once she has been in a room, visiting the home page in the same browser is enough — bookmarks and Slack scrollbacks are a fallback, not the path.
- Understand immediately whether the room is voting, betting, or revealing results.
- If she joined during results, see the current story's outcome without asking the team to recap.
- When the next round starts, be ready to vote without a fresh orientation.
- See a sorted list of who else is in the room, so she can orient against the participant list rather than asking on the call.

### Frustrations

- Landing instantly in the room is better than typing a code, but if the room's name is not prominent on arrival she has no fast way to confirm she opened her team's room — not a stale bookmark from last sprint, not a colleague's room she was copied into by mistake. Without that confirmation she either asks "am I in the right room?" out loud (which Principle 1 is there to avoid) or votes in the wrong room for a few seconds.
- Joining during results shows her the results, but not the context: she sees "5" but not the story title, not how many bet what, not which value was the leading vote. She has to read the room.
- She does not know how the betting layer works on first encounter. The betting modal carries a persistent inline legend (see `user-journeys.md`, Journey A Step 8), but a first-time bettor still has to read it under time pressure while the team waits.
- If she disconnects — coffee-shop wifi, closed tab, background throttling — she has to trust that rejoining will work. It does: her browser holds the room and participant UUIDs, her participant session has a 5-minute grace window server-side, and the room itself survives 3 months of inactivity (Principle 4 in `product-vision.md`). On reconnect she silently reclaims the same seat, vote and bet intact. But she does not know any of that, and the UI currently does little to reassure her in the moment.
- Private-browsing or a cleared cache drops her back to the first-visit path, because the browser forgot. That is fine — the server did not — but the UI has to handle the shift without implying anything was lost.

### Design opportunities her journey surfaces

- Mid-round context strip: "Round 3 — Story: 'API rate limiting' — 5 of 6 voted."
- Reconnect confirmation: when her network blips, a brief "you're back in, nothing was lost" message.
- Prominent room-name display on arrival, treated as a room-identity confirmation surface and not just a header. The room name is a team identifier (per the "Not a single-team product forever" non-goal in `product-vision.md`), so the UI should make it the first thing Lin sees and the thing she can point at if she needs to ask "is this ours?"

### Anti-goals for Lin

- She does not want a forced onboarding tour. She has used voting tools before; if she gets stuck she will ask.

---

## 4. Dev the Accessibility-dependent Participant

### Context

Dev has low vision and uses VoiceOver on macOS. Alternatively, Dev has vestibular sensitivity and uses `prefers-reduced-motion`. Alternatively, Dev is a keyboard-only user because of an RSI. Across all three cases, Dev exercises the accessibility edges of the product and exposes where the WCAG surface area is thin.

Dev is the persona most likely to be silently excluded by a feature that "works fine for everyone." Accessibility is a correctness property for him, not an enhancement (Principle 6).

### Goals

- Navigate the full voting-and-betting flow with a screen reader.
- Identify which teammate is which without relying on color — connection-status indicators must not be color-only.
- Know when a vote has been submitted, when a bet has been placed, when results are revealed — all via screen reader announcements, not visual cues.
- Use the keyboard to vote (arrow keys across the voting cards) and to open and navigate the betting modal.
- Trigger the celebration moment without motion sickness — `prefers-reduced-motion` must be respected for particles, the logo animation, and any future celebrations.
- Use the app on mobile with VoiceOver (iOS) or TalkBack (Android) and get the same completeness of announcement as on desktop.
- Pay less keyboard and screen-reader tax on return visits. Because the browser holds a persistent participant UUID across rooms, the name prompt is a first-visit-to-this-room surface only — one fewer form to navigate each session. The first-visit path must still be fully accessible, but the common-case path gets shorter for him over time.

### Frustrations

- Accessibility debt accumulates in small places: SVG icons without text alternatives on voting cards and progress indicators; color-only status indicators on connection state; missing page titles; low-contrast text that fails the 4.5:1 AA threshold.
- Auto-hiding notifications that disappear before a screen reader has finished announcing them, with no pause affordance.
- Inconsistent heading hierarchy and missing landmark structure make it hard to jump around with a screen reader.
- Error messages not programmatically associated with inputs, so the screen reader does not surface them at the right moment.
- Insufficient focus indicators on `contentEditable` fields (story title, participant name) — he cannot see where keyboard focus landed.
- No skip links; no language declaration on the HTML element; logo animation that ignores motion preferences.
- The 🎲 dice emoji indicating a bettor is perfect — it is redundant signal, not color-only — but only if the screen reader announces it. If the emoji is purely visual, Dev loses signal.

### Design opportunities his journey surfaces

This persona drives the entire Accessibility theme. Key items:

- Fix all known WCAG critical issues before any other feature work.
- Add text labels to all color-coded status indicators (connection, vote state, bet state).
- Notification pause/dismiss controls.
- Skip links and landmark navigation.
- Extend `prefers-reduced-motion` to the logo animation and any new celebrations.
- Programmatic error-to-field association.
- Language attribute on HTML element.

### Anti-goals for Dev

- He does not want a separate "accessible mode." Accessibility is a correctness property (Principle 6), not a toggle. The default experience should be the accessible experience.
- He does not want to be the "accessibility user" treated with deference. He wants the product to work.

---

## Persona weights for prioritisation

When a feature decision affects multiple personas, weight them as follows:

| Persona | Weight | Rationale |
|---|---|---|
| Dev (Accessibility-dependent) | 1.0 | Principle 6: accessibility is correctness. Cannot be traded. |
| Priya (Facilitator) | 0.9 | Without her the room never opens. She is the funnel. |
| Lin (Casual Joiner) | 0.8 | She is the growth surface — the person who decides the team will keep using it. |
| Marcus (Engaged Player) | 0.6 | He is the retention surface but he is also the most tolerant of rough edges. |

These weights are a tiebreaker, not a scoring system. A critical issue for any persona is a blocker.

## What these personas are not

- They are not segmentation for marketing. The product does not have a target-market split.
- They are not user research participants. A real user research program should validate, invalidate, and enrich these with real interviews.
- They are not the only users. Teams will have facilitators who also value the leaderboard (Priya-Marcus hybrid), and engaged players who are also accessibility-dependent (Marcus-Dev hybrid). Design for the hybrid by designing for each edge.
