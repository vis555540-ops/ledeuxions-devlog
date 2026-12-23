# Rune Cave: our walk animation did not look like walking

A short lesson from this week on Rune Cave, our browser pixel dungeon roguelite. We are a tiny team: one human designer who works in architectural design and AI helpers.

Our first walk animation was made by taking one hero sprite and shifting it by 1 pixel for each frame. On paper that is an animation. On screen it was nearly nothing. When we looked closer, two of the frames were pixel-identical. Not similar, identical.

The player who tested it said it plainly: "it doesn't look like walking." He was right, and the numbers agreed with him once we checked.

What we did for now, in code instead of art:

- A bounce of about 4 pixels while moving, so the hero bobs up and down.
- A small tilt of plus or minus 5.7 degrees, alternating, like weight shifting from foot to foot.
- The sprite flips to face the direction of movement.

It is not a real walk cycle, but it reads as walking, and it took little time. Proper hand-drawn walk frames will replace it later.

Two lessons we are writing down so we do not repeat this:

1. Measure frame differences. A quick pixel diff between frames would have shown that two were identical before anyone played it. If frames barely differ, the animation will barely move.
2. Trust the player's eyes. When someone says "this doesn't look right", the first step is to check our own work, not to explain why it should look fine.

Neither lesson is new. We just learned them again, which is how lessons usually stick.
