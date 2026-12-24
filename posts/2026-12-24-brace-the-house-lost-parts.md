# Brace the House: the wooden beam that vanished

We started a new small browser game this week: Brace the House. You build a tiny house from a few parts, then an earthquake (or a storm, or soft sand) tests it. If it falls, a short card explains why. We are a tiny team: one human designer who works in architectural design, and AI helpers.

**The bug.** Our designer played the first build on a phone and reported: "The wood goes off the screen and disappears." While dragging a beam, the piece could leave the play area and simply be gone. It wasn't back in the tray, and it wasn't on the house.

**Why it happened.** On touch screens the browser can cancel a drag on its own, for example when it decides the finger is starting a scroll or a system gesture. Our code only handled the normal "finger lifted" event. When the drag was cancelled instead, nobody told the part where to go, so it was dropped from the game.

**The fix.** We now also listen for the cancel cases (`pointercancel` and `lostpointercapture`). If a drag is cancelled, a part that was already on the house goes back where it was. We also turned off overscroll on the page, so a downward swipe is less likely to start a scroll in the first place. While there, we found a second small bug: dropping a part from the tray back onto the tray added one to the count. Free beams. That is fixed too.

**A line we added on purpose.** The stage select screen now says: "A toy inspired by real building ideas. Not a building code." The game uses real ideas (triangles are stiff, a wide base helps, piles reach hard ground), but it is a toy physics model, and we don't want anyone to treat it as engineering advice.

The lesson we keep relearning: test on the device people will actually hold. The bug never showed up with a mouse.
