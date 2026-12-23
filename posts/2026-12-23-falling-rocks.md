# Rune Cave: falling rocks, fair warnings, and a second floor

Notes from Rune Cave, our pixel dungeon roguelite for the browser, played in portrait. We are a tiny team: one human designer who works in architectural design and AI helpers.

**Falling rocks.** Rocks now keep falling from the ceiling during fights. Each one shows a shadow on the floor about one second before it lands. The rule we set for ourselves: a rock never hits without a warning. If you get hit, you should be able to see that you had time to move.

**The difficulty curve was too short.** The rocks are supposed to get more frequent the longer a fight lasts. In the first version, the difficulty reached its maximum after about 8 seconds. That is so fast that nobody felt it "get harder over time". It was just hard almost immediately. We are retuning it so the ramp happens over roughly 60 seconds, which should make a long fight feel like it is building pressure instead of starting at full pressure.

**A second floor prototype.** We also put together a first version of floor 2:

- A darker blue palette, so you can tell at a glance that you went deeper.
- Enemies have about 1.4 times the HP of floor 1.
- The boss HP goes from 150 to 210.

These numbers are a starting point, not final. They will change after more play.

One thing we keep relearning with tuning: a value that looks reasonable in code can feel completely different in play. The 8-second ramp was only obviously wrong once someone played it. So the plan is the same as always: change the number, play it, measure, repeat.
