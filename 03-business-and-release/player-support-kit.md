# SpellSpleef Player-Support Kit

## Current status

SpellSpleef is still a concept, not a playable game. This kit is a proposed support policy and draft material for a future test or launch. Do not imply that matchmaking, account features, support channels, or a release currently exist.

## Five FAQs

### 1. What is SpellSpleef?
SpellSpleef is a planned competitive multiplayer browser game. Players destroy arena tiles, use random offensive powers, and try to be the last player standing.

### 2. How do powers work?
The current design gives each player one random offensive power per round. Powers require a short charge (target: 0.5–1 second). Movement slows while charging, and damage or knockback interrupts the charge. Activation is automatic when charging completes.

### 3. Can I cancel a charge myself?
No. The current design does not allow manual cancellation. A charge completes automatically unless damage or knockback interrupts it.

### 4. What happens if I fall?
A player who falls is eliminated for the rest of that round and can play again in the next round.

### 5. When can I play, and how much will it cost?
There is no confirmed release date or playable build yet. The planned price is $4.99 as a one-time purchase. Check official Crumpled Wrapper Studios announcements for verified release information.

## Bug-report form template

Copy and complete this when a playable test build exists. Do not request passwords, payment-card information, or unnecessary personal details.

- **Short title:**
- **What happened?**
- **What did you expect to happen?**
- **Steps to reproduce:**
  1.
  2.
  3.
- **How often?** (Every time / Sometimes / Once)
- **Where in the game?** (Menu / Matchmaking / Arena / Power / Other)
- **Browser and version:**
- **Device type:** (Desktop / Laptop / Tablet / Phone)
- **Approximate time of issue and time zone:**
- **Screenshot or short clip (optional):**
- **Can we contact you about this report?** (Optional contact method)

Please avoid including real names, private messages, account credentials, or other people's personal information.

## Helpful support reply template

Hi! Thanks for taking the time to report this.

I'm sorry this interrupted your game. We understand the issue you're describing: **[briefly restate the problem]**.

For now, please try **[safe, relevant workaround, if one is known]**. We haven't confirmed a fix yet, so we don't want to promise one before testing.

If you can, please share **[one specific missing detail]** using the bug-report template. Please don't send passwords or payment details.

Thanks for helping us improve SpellSpleef.

— Crumpled Wrapper Studios Support

## Three community rules

1. **Respect other players.** No harassment, hate speech, threats, targeted abuse or discrimination.
2. **Keep it constructive and relevant.** Criticize mechanics and ideas, not people. No spam, scams, impersonation or misleading claims.
3. **Protect privacy and play fairly.** Don't share personal information, account credentials, exploits for abuse, or other players' private content. Report serious issues privately to moderators.

## First-update plan

**Timing:** Aim for an initial update within the first week after a real public release, provided there is enough verified information. If there is no meaningful fix yet, post a short status note rather than inventing progress.

1. Review bug reports and player feedback from Discord and other official support channels.
2. Group reports into crashes/connectivity, controls, combat clarity, matchmaking and balance.
3. Prioritize blockers first: crashes, failed matches, lost progress (if applicable), and exploits that prevent fair play.
4. Fix and retest the highest-impact issues.
5. Publish a concise update with:
   - What changed.
   - What known issues remain.
   - Any temporary workaround.
   - What the team is investigating next.
   - How players can submit a report.
6. Avoid promising a date for an unresolved fix. State only changes that have been tested.

## Three accessibility options to consider

These are proposals, not finalized features. They should be evaluated during prototype testing.

1. **Remappable controls and input alternatives:** allow players to change key bindings; consider controller support if feasible.
2. **Readable visual feedback:** adjustable UI/text size, high-contrast interface options, and charge-state cues that use shapes/icons as well as color.
3. **Reduced visual intensity:** options to reduce screen shake, flashes, and intense effects while preserving clear gameplay information.

Accessibility should be tested with players who use these options. Avoid treating color alone as the only indicator of charge, damage, or power state.

## Minimal data plan

Collect only what is needed to operate and improve the game.

### Proposed data to collect
- A random player identifier rather than a real name.
- Match events needed for gameplay reliability and balance (for example, match start/end, disconnect, elimination and power use).
- Basic technical diagnostics: browser family/version, game version, error category and timestamp.
- Bug reports voluntarily submitted by players.

### Do not collect by default
- Real names, home addresses, precise location, contacts, microphone recordings, or unrelated browsing activity.
- Passwords or payment-card details in support forms.
- Persistent device fingerprints or cross-site tracking.

### Retention and access proposal
- Keep raw diagnostic logs for a short, defined period (suggested starting point: 30 days), then delete or aggregate them.
- Restrict access to the developer and anyone explicitly assigned support/technical duties.
- Provide a way to request deletion of identifiable support submissions where applicable.
- Publish a clear privacy notice before collecting data; confirm legal requirements for the actual launch territories and age audience.

This is a privacy-minimizing design proposal, not legal advice. The final collection, retention, consent and deletion rules must be reviewed before launch.

## Decisions still awaiting approval

- Which accessibility options are launch requirements versus later improvements.
- Whether the suggested 30-day diagnostic-log retention period is appropriate.
- Which support contact method will be published once the game is ready.
- Whether support will be handled only by the founder initially.