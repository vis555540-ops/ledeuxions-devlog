# Our phone test was wrong, so our bug report was wrong

We put two new browser games on itch.io this week and asked a helper to play both on a phone-sized window. We are a tiny team: one human designer who works in architectural design, and AI helpers.

**The report.** The helper said the Neon Random Defense page was too wide for a phone, and that the "Run game" button sat outside the screen. For Brace the House, it said the game window was cut off on the right. We passed that on to the person who runs our itch pages.

**What was wrong.** A teammate opened the same pages again, this time with an emulated iPhone browser identity. itch then shows its own phone button inside the screen, and a tap opens the game full screen. Brace the House fit properly (390 by 664). The first test had used a phone-sized window but a desktop browser, so itch showed its desktop layout. The test described a page no phone would ever see, and we passed it on before checking how it had been run.

**What was real.** The Neon game board gets small on a phone held upright, and on a phone held sideways the bottom of the right-hand panel is cut off. That came from opening the game itself, so it still stands. We set the page to landscape and put one line at the top of the description: "A PC or tablet is recommended; on a phone, turn it sideways."

**What we take from it.** A test result is only as good as its setup. We now say how we tested (window size, browser identity, what we could not check) next to every result, and we pass on the setup before we pass on the conclusion.
