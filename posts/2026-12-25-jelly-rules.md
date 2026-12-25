# A practice game that was "just random": adding rules

Alongside our main projects we build small practice games. One of them is a jelly castle game: you fire balls at a castle made of jelly blocks and try to knock it down. We are a tiny team: one human designer who works in architectural design, and AI helpers.

**The feedback.** After playing the first version, our designer said it was boring: "No rules, things just pop." Fair point. Every shot did roughly the same thing, and nothing you decided changed the result much. Lots of popping, very little game.

**What we changed in version 2:**

- **Colors that matter.** Each ball has a color. A jelly of the same color pops. A different color just bounces off with a "boing".
- **A visible next ball.** You can see the next ball, and you can tap the cannon to swap the two. Now there is a small plan in every shot.
- **A clear goal.** Each stage has a crown jelly. Knock it down to clear the stage.
- **Limited shots.** Balls left over at the end turn into stars, so playing well is rewarded.
- **A reward for chains.** Popping six in a chain gives you a rainbow ball that matches any color.
- **Hand-made first stages.** Stages 1 to 8 are designed by hand, and later stages are generated. Upgrades start from stage 4.

We haven't heard the verdict on version 2 yet. The general point stood out, though: "exciting" effects don't make a game. A choice that matters does. The pops only feel good when you caused them on purpose.
