**Mind It! v1.69 · Build 198** · 11 December 2026

Lighter animations: the looping effects hold still once nothing has changed for 15 seconds. This is the before/after you approved.

## Lighter animations
- **The Audience window (the laptop's second window):** when it has shown the same thing for 15 seconds, its looping effects pause where they are. These are the light strips along the top and bottom, the glow around the team in play, the Rascala! cat's rocking and the logo's rings. Anything new on the screen plays them on at once from the same spot: a new screen, a score, the next team, a buzz, a reveal or a countdown. While a countdown runs, the window keeps moving.
- **The laptop's Main Menu:** its swaying light beams pause the same way after 15 seconds with no mouse move, click, key or wheel. Any of those starts them again.
- **Only decorative loops pause.** One-off moments (a reveal, a score pop) always play in full. The Rewind It! wheel keeps spinning until the team stops it, however long they take, and the small "working…" spinners keep turning. Nothing about the game changes: rules, timers, scores, saves and the phones all work exactly as before.
- **Measured on the build machine** with 8 teams:
  - the board left alone: about 41% of one processor core before, about 5% after;
  - the Main Menu: about 108% before, about 23% after.

  The build machine has no graphics chip and draws everything in software, so a real laptop uses far less in both cases. Nothing was measured on your laptop.
- **What doesn't change:**
  - Motion Off, Motion Subtle and 📹 Video Call mode stop these effects as before.
  - The Galaxy Tab, the phones, the TV app and the Quizmaster's preview are unchanged.

## Checks
- New check **fix198** runs on the real laptop app. It covers:
  - the Audience window resting (two pictures 1.5 s apart are identical);
  - drawing the same screen again keeps it resting;
  - a score change wakes it at once and it rests again;
  - a running countdown keeps it moving;
  - a one-off effect is never paused;
  - the Rewind It! wheel keeps spinning while the window rests;
  - the Main Menu's beams rest and start again on a mouse move.

  It passed 10 of 10.
- Full test run on the released page: 6561 of 6565 checks passed (256 suites). Two suites passed when run again on their own. The third was a fault in the check itself, which also failed on build 197: it measured the Night Recap with 11–12 teams before its rows had finished sliding in. Fixed, it passed 20 of 20.

## Also
- The Galaxy Tab app and Mind It! TV app are build 198.
- The Mac app and the guides are build 195's (the next new Mac app and guides: build 200).
- Nothing was tried on real devices. The 15-Minute Device Check (in the QC report) is for your own devices.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
