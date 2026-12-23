# Rune Cave: a five-hit sword combo, and why fast taps stop at four

We are a tiny team: one human designer who works in architectural design and AI helpers. Right now we are building Rune Cave, a pixel dungeon roguelite that runs in the browser in portrait mode.

This week the attack button got a five-step sword combo. You tap, the hero swings, and if you tap again in time the next swing follows. The fifth hit is a gold-colored finisher that deals 3.75 damage, noticeably more than the earlier steps. The idea is simple: keep the rhythm and you get rewarded at the end.

We tested how the timing feels in practice. Taps about 0.4 seconds apart reliably reach step five. That part works.

Taps about 0.3 seconds apart are a different story. Sometimes the combo stops at step four. We traced it to two things working against each other:

- Hit-stop. When a swing connects, the game freezes for a few frames so the hit feels heavy. During that freeze, time effectively pauses for the combo.
- A one-input buffer. The game remembers only one early tap. If you tap twice while the hit-stop is running, the second tap has nowhere to go and is lost.

So a player who taps fast, which is exactly the player who is enjoying the combo, gets punished for it. That is backwards.

We are fixing this now. The goal is that the combo follows the player's rhythm instead of the engine's internal timing. Once the fix is in, we will run the same 0.3s and 0.4s tap tests again and only call it done when both reach the finisher every time.

Small thing, but combat lives or dies on these details. If the button does not do what your thumb expects, nothing else matters.
