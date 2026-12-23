# Rune Cave: doors on the wall, key monsters, and a one-second wait

Rune Cave is a pixel dungeon roguelite for the browser, played in portrait. We are a tiny team: one human designer who works in architectural design and AI helpers. Today's notes are about how you leave a room.

**Doors are visible from the start.** Each room's doors now sit on the top wall as soon as you enter. You can see your way out while you fight.

**Doors unlock when every enemy is dead.** That is the default rule, and it is the usual one for this kind of game.

**Key monsters.** In roughly 20% of rooms, one enemy is a key monster. Kill it and it drops a key. Pick up the key and you can leave early, without clearing the rest of the room, and you still get the card reward. It gives you a choice: clear everything, or go for the key and get out.

**Stand one second to exit.** You have to stand at a door for one second before you leave. The point is to stop accidental exits, for example while dodging near the top wall. You leave when you mean to.

**Monsters can no longer stand on doors.** Before, an enemy could end up standing on a door. We changed that, and then measured it instead of trusting it: across 32 rooms, the overlap between monsters and doors was 0 pixels.

That last step is a habit we are trying to keep. "It should work" is not the same as "we checked".
