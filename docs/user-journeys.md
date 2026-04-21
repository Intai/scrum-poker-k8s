# User Journeys

Four end-to-end journeys, each exposing where the current flows succeed and where they hurt. Each journey has: trigger, step-by-step flow, emotional arc, failure points, and design opportunities that follow from them.

The four:

1. **Journey A — First-time facilitator, create to first reveal** (Priya, first use)
2. **Journey B — Share-link joiner arriving mid-round** (Lin)
3. **Journey C — Participant who disconnects and rejoins** (any persona, hostile network)
4. **Journey D — Screen-reader participant completing a full round** (Dev)

---

## Journey A — First-time facilitator, create to first reveal

### Trigger

Priya is running her first planning session with Scrum Poker. She has five teammates on a video call. She has the URL in her browser. She has never used this tool before.

### Flow

**Step 1. Land on home page.**
She sees a single-path Create form — no Join tab, because the share URL is the join credential for everyone else (product-vision Principle 1).

**Step 2. Fill in room name and host name.**
The form has room name, host name, and a voting system dropdown (Fibonacci by default). She leaves the default and clicks Create.

**Step 3. Room created; arrives on voting page.**
The URL becomes the room's UUID-bearing permalink — stable across sprints (product-vision Principle 1). The room's human-readable name is shown prominently in the header so Priya and her teammates can confirm they're in the right room. She notices the room's name still reads "Sprint 41 Planning" from last sprint; she clicks the name inline from the header and types "Sprint 42 Planning". The change broadcasts to every client (room state is shared — product-vision Principle 3), and the same `contentEditable` a11y contract the story title uses applies here (F-D6). Because she is currently the only participant, the voting surface is replaced by a "Waiting for teammates" panel (product-vision Principle 1 solo-room implication) — the share URL with one-click copy is surfaced prominently, which is what she wants right now anyway. The browser also stores the room UUID and Priya's participant UUID locally, so visiting `/` next sprint lands her straight back here without a URL to find or a bookmark to maintain (product-vision Principle 4).

**Step 4. Copy the share link to the team chat.**
She copies the `/rooms/{uuid}` permalink (or clicks a share affordance that copies the same URL). Teammates click; they deep-link straight into the room — no code to type, no Join form, no case-sensitivity trap (product-vision Principle 1; personas.md: Lin's "the click is the join" goal).

**Step 5. Teammates join one by one.**
Participant count rises in the sidebar. The participant list is sorted alphabetically by display name (closes Lin's "sorted list to orient against" goal in `personas.md`). An alphabetical sort is trivially scannable for a known name; it does reshuffle if a participant edits their own name mid-round, but renames are rare and self-initiated so the reshuffle cost is low.

**Step 6. Priya edits the story title inline.**
She types or pastes the first ticket name into an inline-editable title field that accepts both typed and pasted input.

**Step 7. Voting.**
Everyone selects a card. She watches the "voted" count rise in the participant sidebar.

**Step 8. Betting modal appears for each voter.**
After selecting a card, each participant sees the betting modal. Priya picks a bet type (consensus, exact, over/under), a value (for exact or over/under), and a stake in coins — 1 to min(50, current balance), per the Betting mechanics spec in `product-vision.md`. The exact-value and over/under-threshold pickers surface deck-native values — numbers on Fibonacci/Powers/Linear/custom, `XS`–`XL` labels on T-shirt — so the comparison model never leaks through the UI as raw ranks. The modal is self-explaining: an inline legend always shows all three types alongside the controls (consensus — the team lands on one value; exact — a specific value wins; over/under — the final value is above or below a threshold). The legend is not collapsible and not gated on prior use — sporadic users (most estimation rituals run 1–2× per week) reliably forget bet semantics between sessions, and a modal is not a persistent panel where vertical space is scarce. This is load-bearing: the betting layer is the product's differentiator (product-vision), so the modal must teach itself every time rather than relying on a teammate to narrate it or on stored state that doesn't survive incognito, cleared cache, or a different device (personas.md: Lin and Priya's first-session comprehension goal).

**Step 9. Dice emojis appear next to bettors.**
Participants who have bet show 🎲 in the participant list.

**Step 10. All voted and bet → auto-reveal; discussion opens on the same screen.**
The reveal fires automatically once every present participant has both voted and bet. The story title remains visible on the reveal screen — the reveal doesn't swap it out for the outcome; it sits alongside so mid-round joiners landing in results see what was being estimated, and the team has a clear referent for the discussion that follows. The reveal screen names the outcome explicitly in one of three shapes: **consensus** ("Team agreed on 5"), **leading vote** ("Leading vote was 5 — 4 of 6, with 8 and 13 also on the table"), or **tie** ("Tied between 5 and 8 — no leading vote"). These three labels describe the *outcome* of a round (how the vote landed) and are distinct from the *bet types* a participant chooses before reveal (consensus / exact / over-under, per `product-vision.md`). The word "consensus" appears in both lists because it means the same thing in both contexts — unanimous agreement — but "leading vote" and "tie" are outcome-only vocabulary and have no bet-type counterpart. The leaderboard updates provisionally beneath it. If the outcome was consensus, particles celebrate (respecting `prefers-reduced-motion`); on a leading-vote or tie outcome the reveal still happens but the celebration is withheld (product-vision Principle 2 — particles are rationed to unanimous consensus).

The reveal is *not* the end of the round. On the same screen as the outcome and the leaderboard, each participant has a **"persuaded by…" dropdown** that lists the other participants alongside the value each voted. Selecting a teammate — e.g. "I'm persuaded by John and Jane" — changes that participant's vote to match the chosen teammate's value. The dropdown reframes the post-reveal re-vote as a social act of being convinced, not a silent number swap, which is the point of the discussion loop the mechanic was built for. If more than one teammate is selected and they voted different values, the dropdown requires the participant to pick which of those values they're landing on (each teammate's value is shown alongside their name so it's explicit, not a guess). Each change broadcasts and re-evaluates the reveal. The provisional leaderboard shifts live as votes change — every participant sees the coin deltas that would apply if the round finalised now, making the social stakes of a vote change visible rather than hidden behind a Reset click. Bets themselves are locked at the reveal moment: stakes and bet types cannot be edited during the discussion window, even if the bettor's own vote changes via the persuaded-by dropdown (product-vision Principle 2). The leaderboard moves; the stakes do not. Once every present participant has landed on the same value, consensus locks: the dropdown enters an explicit locked state ("Consensus reached · vote closed", icon + label, announced via `aria-live`) and further vote changes are blocked. The leaderboard shown during this window is provisional — bets will resolve against whatever the round's final post-discussion vote turns out to be, and the live shift is a projection, not a commit. The manual Reveal button is hidden for the duration of the discussion window (per `product-vision.md`:33 — it has no job post-reveal) and reappears when the next round's voting phase begins.

**Step 11. Priya clicks Reset — the round concludes.**
Reset is the moment the round is finalized: the leaderboard tally for this round is locked in (bets resolved against the final post-discussion vote), votes clear, and a new round begins. Reset is a shared control (product-vision Principle 3) — any present participant can click it, not just Priya; the outcome-naming confirm is the guard, not a role gate. The browser's stored room and participant pointers persist across the reset — a reset is a round boundary, not a room boundary, so nothing in local storage needs to change.

### Emotional arc

```
excitement  |                          x    (step 3: room created)
            |                         x x   (step 10: reveal)
curious     |  x                     x   x
            |    x   x   x   x      x     x (step 11: back to start)
neutral     |      x       x   x
            |         x       x
tentative   |_______________________________
             1  2  3  4  5  6  7  8  9 10 11
```

Highest points: step 3 (it works, she has a URL to share), step 10 (the reveal is punchy).
Lowest point: steps 7–8, where she is not sure if she should reveal manually or wait for auto-reveal (covered by F-A1).

### Failure points

**F-A1. Unclear whether to reveal manually (resolved via early-reveal confirmation).**
Auto-reveal fires when all present participants have voted and bet, but for a first-timer this is not discoverable. Clicking the Reveal button before every present participant has voted and bet surfaces a confirmation that both guards against the accidental early reveal and teaches the mechanic — it names the holdouts ("3 of 6 haven't voted/bet") and tells her the reveal will fire automatically once everyone has bet, so she can cancel and wait. The dialog does not appear when auto-reveal conditions are already met (by then the reveal has already fired and the button is a no-op). This makes the Reveal button self-explaining on first click rather than requiring a separate pre-click affordance. The confirm is not Priya-specific — manual Reveal is a shared control (`product-vision.md` Principle 3), so the dialog fires for whichever participant clicks Reveal, whether that's the facilitator or anyone else. The naming-the-holdouts text and the "Reveal anyway / Wait" actions are identical regardless of who triggered it.

**F-A2. She accidentally resets mid-discussion.**
The reset button is prominent; there is no confirmation. Her cat walks across the keyboard and the round is gone. Reset is the round's *conclusion* — not just a vote clear — so an accidental click destroys a provisional leaderboard state and a live discussion/re-vote window at the same time. The fix is twofold: (a) Reset only exists **post-reveal** — pre-reveal there is nothing to finalize (votes and bets are freely editable by their owners), so the button is simply absent and the pre-reveal accidental-reset case disappears entirely; (b) post-reveal, clicking Reset opens a short confirm dialog that names the outcome being locked in ("Team agreed on 5" / "Leading vote was 5; no consensus" / "Tied between 5 and 8; no leading vote"), states that bets resolve against it and the leaderboard row will be locked in, and offers "Keep discussing" / "Start next story." The dialog doubles as a last-chance teaching surface: the team sees what the provisional state will commit to before it commits.

**F-A3. Private-browsing / cleared-cache lands on the first-visit flow.**
The old failure — "forgot to bookmark, lost the room next sprint" — is closed by the browser-stored room UUID: `/` auto-redirects into the stored room, so the bookmark is no longer load-bearing. Deliberately creating a new room overwrites that pointer, but this is not a failure mode worth guarding with a dialog — the share URL in team chat is the durable artifact, creating a room takes seconds, and "create new room" is almost always intentional. A passive breadcrumb on the create path ("you're currently in '{current room name}'") is enough context without gating the action. The real concern is the private-browsing / cleared-cache case: a user whose browser forgot the stored UUIDs lands on the first-visit path. That is correct behaviour — the server kept everything — but the UI must not imply data was lost ("please re-enter your name" is fine; "your session has expired" is a lie).

### Design opportunities

- **Post-creation voting-system change (committed feature):** shared control to change the room's voting system between rounds — any present participant can change it, consistent with Principle 3 (room state is not facilitator-gated). Blocked mid-round. No leaderboard reconciliation needed — past rounds' payouts are already resolved numbers; future rounds resolve against the new card set.
- **Reset confirm with outcome summary (closes F-A2):** Reset only exists post-reveal; clicking it opens a confirm that names the round's outcome (consensus / leading vote / tie), states what will be locked in, and offers "Keep discussing" / "Start next story."
- **Home-page auto-redirect (closes F-A3).** The browser-stored room UUID means `/` lands Priya back in the team's room automatically — no bookmark prompt needed.
- **Early-reveal confirmation (closes F-A1):** clicking Reveal while any present participant has not voted or bet opens a short, specific confirm. Names the holdouts ("3 of 6 haven't voted/bet"), tells the facilitator that auto-reveal will fire automatically once everyone has bet, and offers "Reveal anyway" / "Wait." Suppressed once auto-reveal conditions are met. The dialog is both the guard and the teaching moment, so a separate pre-click "reveal will happen automatically" affordance is not needed.

---

## Journey B — Share-link joiner arriving mid-round

### Trigger

Lin gets a Slack ping at 10:03 for a 10:00 planning meeting. The message contains the share link. She clicks.

### Flow

**Step 1. Click share URL.**
The URL carries the room's UUID. She deep-links straight into the room — no code to type, no Join form, no case-sensitivity trap (product-vision Principle 1; Lin's "the click is the join" goal in `personas.md`). The room's human-readable name appears prominently at the top so she can confirm she's in the right room (Lin's room-identity confirmation surface in `personas.md`).

**Step 2. Lightweight in-room name prompt (first visit only).**
A small prompt asks for her display name without hiding the room — the current story, participants, and results stay visible around it, so she orients while she names herself rather than being gated on a pre-join form. (She still can't vote until she submits, but she's not blocked from *seeing* what's happening.) **This is a first-visit surface only.** On any return — next morning, later the same day, same browser-tab-closed-and-reopened — the stored participant UUID lands her straight in the room with no prompt, and `/` visits and share-link clicks produce the same deep-link (the browser does the identification both ways).

**Step 3. Name submitted; she's in.**
Her seat is reserved; the WebSocket subscription confirms. The click-through was the join; there is no separate Join button to press. The browser stores the room UUID and her participant UUID at this point — subsequent visits in this browser will auto-redirect and auto-reclaim her seat. Her display name is editable at any time from her own participant row, so a typo at the prompt is self-correctable without facilitator help.

**Return-visit variant (Steps 1–3 compressed).**
Next morning Lin opens her laptop and hits `/`. Her browser's stored room UUID auto-redirects her into the room; the stored participant UUID reattaches her to her existing seat. No share-link needed, no name prompt. She lands at Step 4 (or wherever the room currently is). This is the typical return-visit shape and the payoff for Principle 4 and the "type her name once" goal in `personas.md`.

**Step 4. Land in the room.**
Because the round is already in the results phase, she sees the current results — leading vote, leaderboard state — not a blank voting screen.

**Step 5. Orient.**
She looks at the screen. She sees a number. She does not immediately know: what story was this? Who voted what? Should she have voted? Is she expected to bet now?

**Step 6. Facilitator resets; round 2 begins.**
Cards reappear; she can now vote.

**Step 7. She votes.**
Betting modal appears. The inline legend is always shown — consensus / exact / over-under each explained in one line alongside the control itself (see Journey A Step 8 for the committed shape). She picks a type, a value (where applicable), and a stake in coins, or she explicitly chooses skip-bet — a legitimate, understood choice rather than a confusion escape hatch.

**Step 8. Reveal.**
Result displays. Particles fire only if the vote was unanimous (product-vision Principle 2); on a split vote the reveal still happens but without the celebration.

**Step 9. She asks in the chat: "did I just lose points?"**

### Emotional arc

```
engaged     | x x x                                 (steps 1–3: share link works)
curious     |           x       x   x              (step 6: reset; step 8: reveal;
            |                                       step 9: "did I lose points?")
tentative   |             x                        (step 7: betting, first legend)
confused    |       x x                            (steps 4–5: arrived, no context)
            |___________________________
             1  2  3  4  5  6  7  8  9
```

Highest point: steps 1–3 (the share link just works; she's impressed).
Lowest point: steps 4–5 (she is in the room but does not know what is happening).

### Failure points

**F-B1. Result-without-context.**
She lands on the results phase and sees the leading vote, but not which story was being estimated, how many voted, or who won any bets. She is parachuted into the outcome with none of the setup.

**F-B2. She does not know the facilitator can see her.**
She does not know if joining sends a notification to the team, so her arrival feels ambiguous — has anyone registered that she's here, or is she silently observed? Addressed by pairing a self-confirmation (see Reconnect/join confirmation below) with a team-wide arrival toast so arrival is explicit on both sides.

### Design opportunities

- **Story title + reveal-age in the main room header:** the primary UI must carry the current story title and "revealed 2 min ago" timestamp so a late joiner orients from the main header, not a separate strip. Round counting and vote count belong elsewhere — the count lives on the participant list, and round numbers aren't shown at all.
- **Reconnect/join confirmation:** a brief, accessible announcement to the joining participant ("You're in, Lin. Current round is revealing.") that passes to screen readers and visual users alike.
- **Team-wide join toast:** a short toast on other clients ("Lin joined") so arrival is acknowledged rather than silent. Follows the shared toast contract (F-D5): auto-dismiss is fine, but hover or keyboard focus halts the timer and every toast carries an explicit, keyboard-reachable dismiss affordance. Announced via `aria-live=polite` so it lands for screen readers without interrupting. Rate-limited / coalesced when multiple participants arrive in quick succession to avoid spam on chatty rooms.
- **Participant self-highlight:** the participant's own row in the list is visually distinguished; reinforces "you are here."

---

## Journey C — Participant who disconnects and rejoins

### Trigger

Mid-round, a participant's laptop sleeps, or their VPN cycles, or they walk from the desk to the kitchen and wifi drops. They are on a slow/unreliable network; the client must tolerate 500ms+ latency without losing state.

### Flow

**Step 1. Voting underway; they have voted.**
Their vote is registered on the server and broadcast to the other clients in real time.

**Step 2. Network drops.**
The client loses the WebSocket. Connection status indicator changes (today a colour-only indicator — a known accessibility gap).

**Step 3. Server marks them disconnected.**
Other participants see their disconnect state in the participant list.

**Step 4. Room persists.**
A 5-minute grace window keeps their seat reserved. Any present participant has the option to disconnect them if the team wants to proceed — "Disconnect Others" is a shared control, consistent with Principle 3 (state is shared, not forked) and with Priya's anti-goal of avoiding a facilitator-only mode that hides controls from the rest of the team. The control is available in every room phase — voting, betting, reveal, discussion, idle between rounds (per `product-vision.md`:51) — not only during a post-disconnect grace window; the confirm dialog naming the target participant is the guard, not a phase gate. The action is gated by a confirmation dialog naming the participant about to be removed, so the high-stakes nature of the control is handled at the point of action rather than after the fact. Disconnect Others acts on *other* participants only — self-disconnect is the explicit "Leave Room" action (clears the home-page auto-redirect for the room but preserves the participant UUID, so a later share-link rejoin reclaims the seat and wallet — see the Leave variant below). No product-level rate limit sits on top of Disconnect Others: gating it would contradict Principle 3, and the team is trusted to handle misuse socially. When a participant is disconnected by someone else, they see an explicit "You were disconnected by {name}" full-screen message (same weight as the "You left {room name}" screen in the Leave variant) rather than a generic "connection lost" — transparent and accountable is kinder than opaque. The message is terminal for that session and only renders if the participant is online at the moment of disconnect. If they were offline (tab closed, network dropped) when Disconnect Others fired, the message is lost — the server has invalidated their (room, UUID) association, so their next share-link visit to this room fails to reattach (landing on the home-page create-new flow) even though the UUID itself is still valid for other rooms the browser joins. This is deliberate: a disconnected participant who wasn't there to see it has no standing reclaim, and we don't want to re-litigate a social decision the team already made.

**Step 5. Their vote stays.**
Their disconnect does not shrink the present set during the 5-minute grace window (Principle 2), so auto-reveal waits: a transient wifi blip cannot finalise the round behind their back. If the team wants to proceed before the grace expires, someone uses Disconnect Others to make the exit explicit — that shrinks the present set and fires auto-reveal, with their already-placed vote and bet still counted. Manual Reveal is also available as an override. A deliberate "Leave Room" action by the participant themselves has the same effect as Disconnect Others for auto-reveal purposes.

**Step 6. They reconnect.**
The client re-subscribes using the stored participant UUID; the server recognises them and reattaches them to their existing seat. This path is uniform across all disconnect shapes — transient WebSocket drop, tab close, laptop sleep, `/` revisit in a new tab — because the browser always carries the same room and participant pointers. Their vote, bet, skip-bet state, and leaderboard entry are server-authoritative (the stored UUID just tells the server which participant is reconnecting), and they reattach without a name re-entry.

**Step 7. They see current state.**
Depending on timing, they land in voting, betting, or results — equivalent to the mid-round join case.

**Step 8. Their bet state is preserved.**
Whatever they had submitted before the drop — a placed bet, a skip-bet, or nothing yet — is intact on the server and reattaches on reconnect.

**Step 9. Their leaderboard score is intact.**
Scores survive reload — the server is authoritative, the client's reattach just re-renders the existing state.

**Step 10. Variant — failed reconnect after room cleanup.**
If the disconnect was long enough for server-side cleanup (3 months of inactivity per Principle 4), the client's next reconnect attempt finds no room for the stored auto-redirect pointer. The client clears that pointer (the participant UUID itself stays — it's still valid for any other room the browser joins) and shows an explicit "this room was cleaned up after 3 months" screen with a path forward — create a new room, or enter a share URL. This is distinct from a transient network failure and should not read as one.

### Variant — Deliberate leave via Leave Room

**Trigger.** A participant is done — meeting ended early for them, they're joining a different team's room, they want to vacate a seat — and uses the explicit Leave Room action.

**Flow.**

1. **Affordance.** Leave Room is available from the participant's own row in the participant list (opened via a menu on their row) — consistent with Principle 3's rule that controls acting on oneself live with the self. Always visible; not gated by room state.
2. **Confirm dialog.** Short, specific, non-anxious copy: *"Leave {room name}? You can rejoin any time using the share link."* Two actions: "Leave" / "Stay." No warnings about data loss — there is no data to lose (Principle 4).
3. **On confirm.** Server marks the participant as departed (not disconnected — this is explicit exit). The present set shrinks immediately. Any vote and bet the leaver had already placed remain counted for the round — Leave shrinks the present set and clears the leaver's identity going forward, but does not retract committed round artefacts. This matches Disconnect Others' behaviour (a leaver cannot retroactively change the outcome by walking out) and keeps payout resolution deterministic. If the shrink brings the room to "all remaining present participants voted and bet," auto-reveal fires (Principle 2) with the leaver's vote and bet still in the tally; the leaver does not see it — they have already left the round.
4. **Local storage.** Browser clears the home-page auto-redirect pointer for this room so `/` no longer sends the leaver back automatically. The participant UUID itself is **not** cleared — it remains the leaver's identity for this room and is what lets a later rejoin via share URL reclaim the same seat, wallet, and leaderboard entry (product-vision Principle 4). Other rooms the browser has visited are unaffected.
5. **Leaver's next screen.** A brief "You left {room name}" confirmation with two paths forward: *"Create a new room"* (the primary home-page action) and *"Paste a share link"* (for the case where they're joining another room). Not a blank home page — the confirmation closes the loop so the action doesn't feel like an accidental redirect.
6. **Teammate-side.** A short toast: *"{name} left the room."* Follows the shared toast contract (F-D5): auto-dismiss with hover/focus halting the timer and an explicit keyboard-reachable dismiss affordance. Announced via `aria-live=polite` for screen-reader parity with the join toast (Journey B). Coalesced if multiple participants leave in quick succession.
7. **Rejoin.** The share URL still works. Because the participant UUID stayed in local storage, clicking the share URL again reattaches the leaver to their existing seat with their previous wallet balance and leaderboard entry intact — no name prompt, no fresh 100-coin reset. Leave and Disconnect therefore have the same rejoin semantics for wallet and identity; they differ only in (a) what triggers the present-set shrink (explicit exit vs. another participant's action) and (b) whether the home-page auto-redirect is cleared.

**Failure points.**

**F-C6. Leaver sees the reveal flash before the page changes.**
If their Leave triggers auto-reveal, there's a race between the reveal broadcast and their own client tearing down. Spec: the leaver transitions to the "You left" screen immediately on confirm; they do not see the reveal even if their departure triggered it. Prevents a confusing "did I just see the result?" moment.

**Design opportunities.**

- **Leave Room self-row affordance** — keeps the self-action with the self, mirrors Disconnect Others' on-other-rows placement.
- **"You left" confirmation screen with rejoin paths** — closes the loop so Leave doesn't feel like an ejection.
- **Symmetric leave/join toasts with `aria-live`** — accessibility parity with Journey B's arrival toast.

**Emotional arc note.** The Journey C arc below covers the disconnect-rejoin path. The Leave variant's arc is short: deliberate → brief hesitation at confirm → satisfied (clean exit). Not worth a separate ASCII diagram; the flow text carries it.

### Emotional arc

```
relieved    |                               x  x   (steps 8–9: nothing lost)
engaged     | x                         x          (step 1: voting; step 7: back in)
uncertain   |                       x              (step 6: reconnecting)
anxious     |    x  x  x  x                        (steps 2–5: dropped, unknown state)
            |_____________________________________
             1  2  3  4  5  6  7  8  9
```

Highest point: step 9 (nothing was lost).
Lowest point: steps 2–5 (they do not know if they are still in the game).

### Failure points

**F-C1. Colour-only disconnect indicator.**
A critical accessibility failure: a user with low vision or colour blindness cannot tell they've been disconnected, and a user using a screen reader gets no announcement of the state change. Connection state must carry both an icon/label and an `aria-live` announcement.

**F-C2. No "nothing was lost" reassurance on reconnect.**
After reconnect they see the room state, but they do not get an explicit "welcome back, your vote and bet are still in." They learn it by noticing their row has the checkmark. Passive confirmation is worse than active reassurance — and with the stored participant UUID making the server-side reclaim deterministic, the reassurance toast can be specific: "Welcome back, {name}. Your vote and bet are still in." No ambiguity about whether the server recognised them, because the UUID handshake says it did.

**F-C3. Ambiguous "should I wait or rejoin?"**
When the network drops, the app does not tell them whether to wait (it will reconnect) or reload (start fresh). A reload would work — the leaderboard persists server-side — but users who do not know that panic.

**F-C4. The 5-minute cleanup grace is invisible (and the 3-month cleanup even more so).**
A 5-minute grace period keeps the seat after a disconnect, but users do not know it exists. The stored room UUID now makes rediscovery trivial — a user who closes the tab and returns 10 minutes later can hit `/` and auto-redirect back into the room, so the 5-minute grace matters less for finding-the-room and more for keeping-the-seat. The real gap is the failure tail: after 3 months of inactivity the server cleans up the room, and the next reconnect attempt finds nothing. The client should clear its stored pointers and show a "this room was cleaned up after 3 months" screen rather than a generic error (see Step 10 variant above).

**F-C5. Private-browsing / cleared-cache lands on the first-visit path.**
A user whose browser forgot the stored UUIDs (incognito window, site-data cleared, different device) lands on the first-visit path — name prompt, share-link needed. This is correct behaviour; the server kept everything. But the UI must not imply data was lost ("please re-enter your name" is fine; "your session has expired" is a lie).

### Design opportunities

- **Status indicator with text + icon:** replace colour-only connection state with icon+label+aria-live announcement. Closes the WCAG critical on the connection-status component and benefits all users.
- **Reconnect confirmation toast:** "You're back. Your vote and bet are still in." Accessible. Dismissible.

---

## Journey D — Screen-reader participant completing a full round

### Trigger

Dev joins a room using VoiceOver on macOS and Safari. He has already learned the app exists; his teammates use it.

### Flow

**Step 1. Land in the room via share URL.**
Under Principle 1, clicking the share URL deep-links him straight into the room — no Join form to navigate, no code to type. Each view must have a unique page title ("Scrum Poker — {room name}") so VoiceOver announces context rather than a URL; missing page titles is a critical accessibility gap to close.

**Step 2. Focus lands on the in-room name prompt (first visit only).**
There is no Join tab — the URL did the joining (Principle 1). On a first visit, keyboard focus should land on the lightweight in-room name prompt as the first meaningful focusable control after the room landmark. On a return visit — browser has the stored participant UUID — Steps 2 and 3 are skipped entirely and focus lands on the voting cards or current-state region instead.

**Step 3. Type his name (first visit only).**
Under the UUID-URL model there is no room code to enter — just his display name. The input must carry an accessible label (`aria-label` or associated `<label>`). On any return visit the browser's stored participant UUID skips this step entirely — the reattach is silent, the name prompt is not rendered, and Dev lands directly at Step 5. Fewer form fields to tab through on repeat use; the first-visit accessibility requirements above still apply in full.

**Step 4. Submit. WebSocket connects.**
Connection status must live in an `aria-live="polite"` region so screen-reader users hear state transitions.

**Step 5. Land on voting page.**
The voting cards must be a radio group with `role="radiogroup"`, `aria-label="Story complexity estimation"`, and full `aria-checked` state on each option.

**Step 6. Hear the story title.**
The story-title field is inline-editable and uses `contentEditable`; it must expose a keyboard-accessible editing pattern with a clear label and edit state for screen readers.

**Step 7. Navigate voting cards with arrow keys.**
Arrow-key navigation across the radio group is a requirement and a genuine strength of the pattern.

**Step 8. Select a card with Space.**
Space selects the focused card and flips `aria-checked` on that option (clearing it from the others).

**Step 9. Betting modal opens.**
The modal must trap focus for the duration it is open, with a visible focus indicator on every focusable control and a keyboard-reachable close affordance.

**Step 10. Fill the bet.**
Form fields in the modal — bet type buttons, value dropdown (deck-native values: numbers for numeric decks, `XS`–`XL` labels for T-shirt), stake input (current balance announced alongside, so Dev knows his upper bound without hunting for it) — need accessible names and associations.

**Step 11. Submit the bet.**
Dice emoji appears next to his name in the participants list. For this to register on a screen reader, the emoji must be in an accessible-name context ("placed a bet"), not a decorative one.

**Step 12. Wait for others. Auto-reveal.**
The reveal announces via `aria-live` — "the leading vote is 5" or similar — and this announcement fires on every reveal, including split votes. Particles fire only on unanimous consensus (product-vision Principle 2), and are suppressed under `prefers-reduced-motion` regardless. For Dev the `aria-live` announcement is the load-bearing signal; the particles are an optional garnish he may not perceive and does not need to.

**Step 13. Persuaded-by dropdown is reachable.**
After the reveal `aria-live` announcement fires, the persuaded-by control is a first-class landmark on the reveal region — reachable by skip-link or landmark navigation without hunting through the leaderboard or discussion chrome.

**Step 14. Dropdown a11y contract.**
Native `<select multiple>` is the safest default; each option reads *"{Name} — voted {value}"* so name and value are in one announcement. If Dev selects multiple teammates who voted different values, a follow-up prompt appears inline (not a modal), focus moves to it, and it asks which value Dev is landing on.

**Step 15. Live leaderboard shifts are scoped.**
When any teammate's vote changes, the provisional leaderboard reprojects (Principle 2). Only *Dev's own row* auto-announces via `aria-live=polite`; broader leaderboard changes are reachable via a landmark but do not auto-announce — avoids a stream of "Alice moved to rank 3 / Alice moved to rank 2 / …" spam during active discussion.

**Step 16. Consensus-lock announcement.**
When every present participant lands on the same value, the dropdown enters its locked state (*"Consensus reached · vote closed"*, icon + label, `aria-live` per Principle 2). This is the payoff announcement the mechanic exists for.

**Step 17. Final leaderboard update on Reset.**
The commit moment, distinct from the live projection shifts in Step 15. Screen reader should announce leaderboard changes, at least for the participant's own row.

**Step 18. Notification: "Round complete" or similar.**
Notifications that auto-hide after 5 seconds with no pause fail WCAG 2.2.1 (Timing Adjustable). For Dev, this means announcements disappear before he can navigate to them.

### Emotional arc

```
hopeful     |  x                                                             (step 1: share URL lands him in the room)
engaged     |     x  x              x                    x  x        x       (steps 2, 3, 7, 12, 13, 16: tab focus, aria-label, arrow-key nav, reveal aria-live, dropdown landmark, consensus-lock payoff)
tentative   |           x  x     x        x        x            x  x  x     (steps 4, 5, 8, 11, 14, 15, 17: aria states uncertain, emoji as signal, dropdown contract, scoped shifts, final leaderboard)
frustrated  |                 x        x  x                                  (steps 6, 9, 10: contentEditable, modal focus trap, bet-modal labels)
uncertain   |                                                             x  (step 18: notification auto-hides before he can read it)
            |__________________________________________________________
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18
```

Highest points: step 1 (share URL just works), steps 7, 12 (arrow-key navigation is a genuine strength; the reveal's `aria-live` announcement is the load-bearing payoff), and step 16 (the consensus-lock announcement is the mechanic's payoff).
Lowest point: step 18 (the round-complete notification disappears before Dev can navigate to it). Frustrated troughs at 6, 9, 10 (contentEditable keyboard access, modal focus trap unconfirmed, bet-modal form labels not all verified). Tentative stretches across 14–15 and 17 (dropdown a11y contract and scoped leaderboard shifts are requirements that break silently if missed).

### Failure points

**F-D1. SVG icons lack alt/aria-labels (critical).**
Decorative-looking SVGs that carry meaning — the selected-vote check, the room-code badge, voting-progress indicators — need accessible names. Without them Dev cannot tell what the icons mean.

**F-D2. Colour-only status indicators (critical).**
Connection state and card-selection state are conveyed primarily by colour; Dev does not perceive the change. Every state needs an icon or text label alongside the colour.

**F-D3. Low text contrast (critical).**
Several text styles fall below WCAG AA's 4.5:1 minimum and must be reworked to meet it.

**F-D4. Missing page titles (critical).**
No unique titles for different views; VoiceOver announces URLs instead of context.

**F-D5. Auto-hiding notifications (major).**
Notifications auto-hide after 5 seconds with no way to halt or extend the timer — a WCAG 2.2.1 (Timing Adjustable) failure. For Dev the sequence is: the `aria-live` region announces, he tabs toward the notification, begins reading — and the notification vanishes mid-read. Five seconds is the whole budget for hearing, navigating, and reading, which is not enough. The fix is twofold: (a) **hover/focus halts the timer** — the auto-hide countdown pauses as soon as pointer hover or keyboard focus enters the notification, so engaging with it keeps it on screen; the timer resumes (or the notification stays open until dismissed) once focus leaves; (b) **explicit dismiss affordance** — a visible, keyboard-reachable close control so the user ends the notification on their own terms rather than racing a 5-second clock. Together these mean the notification is readable at Dev's pace, not the timer's.

**F-D6. ContentEditable keyboard access (major).**
The inline story-title and room-name fields share a `contentEditable` implementation and both lack proper keyboard interaction patterns and state exposure for screen readers. The story title is exercised every round; the room name is rarely edited but is always editable per Principle 3, so the same a11y contract must apply — any fix here is a two-field fix, not a one-field fix.

**F-D7. Missing skip links (minor).**
Dev tabs through the entire header to reach the voting cards every time.

**F-D8. Persuaded-by dropdown with custom combobox lacks keyboard/screen-reader patterns (major).**
If the dropdown is implemented as a custom component without a full ARIA combobox contract, Dev cannot use it. The discussion-loop mechanic becomes sighted-only, which breaks Principle 6 on a first-class feature.

**F-D9. Live leaderboard shifts announce noisily (major).**
A naive `aria-live` wrapping the whole leaderboard fires once per vote change, producing announcement spam during an active discussion. Default must be scoped to Dev's own row; broader changes landmark-reachable, not auto-announced.

### Design opportunities

The entire Accessibility theme is driven by this journey:

- **Fix WCAG critical (SVG alt text, page titles, colour-only indicators, contrast):** the known critical issues, grouped.
- **Icon + text + aria-live for connection status:** already referenced in Journey C.
- **Notification pause/dismiss controls:** fixes F-D5.
- **Skip links and landmark navigation:** fixes F-D7.
- **Non-audio nudge pathway:** addresses the conflict between a visual nudge surface and a screen reader already talking (audio nudges are out of scope — see memory/product-vision direction).
- **Programmatic error-to-field association:** fixes a major issue on the home page form.
- **Language attribute on `<html>`:** fixes a minor.
- **Focus trap and focus indicator in betting modal:** ensures the modal traps focus and every control has a visible focus indicator.
- **`aria-live` reveal announcement:** ensures step 12 talks when it should.
- **Persuaded-by dropdown a11y contract:** prefer native `<select multiple>`; if custom, full ARIA combobox. Option text includes both teammate name and their voted value. Fixes F-D8.
- **Scoped leaderboard live-region:** own-row polite announcement; broader shifts reachable via landmark rather than auto-announced. Fixes F-D9.

---

## Cross-journey insights

### Pattern 1. The mid-round-join problem is also the disconnect-rejoin problem.

Journey B and Journey C converge in the same orientation gap: a user lands in a room whose state they did not co-author. Any solution for one (e.g. a richer room header, or a reconnect toast) should be tested against the other.

### Pattern 2. The first-time facilitator and the first-time joiner meet the betting modal on the same terms.

Journey A step 8 and Journey B step 7 are the same moment from two vantage points: a participant sees the betting modal. The committed response is a single shared surface — the inline bet-type legend inside the modal itself, always visible and non-collapsible for every participant on every round. It lives in the modal rather than in a separate onboarding pass precisely because both the facilitator and the late joiner need it in exactly the same place, at exactly the same moment, and neither of them wants a wizard. The legend is not gated on prior use (sporadic users reliably forget bet semantics between sessions) and not collapsible (a modal has no spare vertical real estate for an accordion).

### Pattern 3. Colour-only state is a principle-6 failure that shows up everywhere.

Journey C F-C1 (connection) and Journey D F-D2 (vote selection, connection) both cite colour-only indicators. This is not two bugs; it is a systemic design failure. A single design system principle — "every state has an icon or text label" — closes it.

### Pattern 4. Persistence is load-bearing and now visible via the browser pointer.

Journey A F-A3 used to read "forgot to bookmark, lost the room next sprint." That failure is closed: `/` auto-redirects into the stored room, and returning participants reattach silently via the stored participant UUID. Journey C F-C4's 5-minute grace is still invisible on its own, but the stored UUID makes rediscovery trivial — a user who closes the tab and returns 10 minutes later finds the room by hitting `/`, not by remembering a URL.

What remains invisible is the failure tail: the 3-month server cleanup (Journey C Step 10 variant) and the private-browsing / cleared-cache cases. Those need explicit, accurate UI — a "this room was cleaned up" screen and a "your browser forgot; the server did not" first-visit path — but they are edge cases, not the daily experience.

### Pattern 5. Reveal is strong; setup is where the ambiguity lives.

Steps 10–11 in Journey A are punchy, and the reveal screen carries its own second act on the surface: the outcome is named explicitly (consensus / leading vote / tie), the leaderboard is marked provisional, and the "persuaded by…" dropdown makes the re-vote a visible, social act rather than a hidden mechanic. The design priority for new-user onboarding is therefore the pre-reveal flow — the betting modal, the holdouts, the first-round orientation — not the reveal moment, which is already load-bearing by design.
