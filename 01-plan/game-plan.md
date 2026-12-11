# SpellSpleef — Game Plan

## Core concept

A browser-based competitive Spleef game. Players fight on a layered arena, destroy tiles, and try to make opponents fall. Each player receives one random offensive power per round. Powers require a short charge before they activate.

## Arena

- Classic, simple Spleef arena.
- 8–10 layers.
- Players destroy tiles to open holes and make opponents fall.
- A player who falls is eliminated until the next round.

## Combat and power rules

- Each player receives one random power per round.
- The planned power pool contains 4–6 carefully balanced offensive powers.
- Powers should be equally strong overall.
- A power takes 0.5–1 second to charge.
- Movement is slowed while charging.
- Opponents can see subtle visual cues that indicate charging.
- Any damage or knockback interrupts and cancels the charge.
- Players cannot manually cancel a charge.
- When the charge completes, the power activates automatically.

## Round flow

1. Players spawn and receive their random powers.
2. Players move around the layered arena, destroy tiles, and use charged powers.
3. Players who fall are eliminated until the next round.
4. The round continues until one player remains.

## First milestone

**Playable prototype.** Build and test the core movement, tile destruction, charging, power activation, and elimination loop before expanding the project. Multiplayer matchmaking is a must-have feature, but core mechanics can be prototyped and tested before networking is added.

## Design risks to manage

- **Solo-developer scope:** Stage development and avoid building every planned system at once.
- **Combat clarity:** Preserve clear feedback for charge state, interruption, and automatic activation.
- **Game identity:** Make random charge-based offensive powers the central differentiator alongside layered Spleef gameplay.
