**Mind It! v1.69 · Build 199** · 11 December 2026

Fixes from the full check before you host on Sunday, mostly the Online Mode check with the Audience window.

## Fixed
- **A Daily Double wager that wouldn't lock (Online Mode, or any game with phones connected).** On a Daily Double, the laptop's wager card was swapped twice a second for the general wager list, which has a Save button for each team. If you typed the amount and pressed **Lock wager & show question** without pressing Save, nothing happened and no message showed. The Daily Double card now stays as it is, keeps what you typed, and Lock locks it. If you press Lock with nothing typed, you get the usual "Type the wager…" message instead of nothing. This had been in the app long before build 198.
- **The Audience window now rests on the Mastermind It! wager screen too.** Build 198's 15-second rest never started there: while waiting for wagers, the laptop redraws that screen twice a second, and each redraw looked like a change. Now it rests like the other screens, and the "Waiting…" dots keep pulsing.

Nothing else changed: rules, timers, scores, saves and the phones work as before.

## Checks
- The new check for these two fixes passed 9/9 on the real laptop app with the Audience window. On build 198 it fails, as it should.
- The Online Mode check with the Audience window passed 5/5: two whole games with phones, 6 and 10 teams. Three more shorter runs with other random choices passed 4/4 each.
- Sunday-morning games (the clock set to Sunday 13 December 09:30, plus one game across midnight): 9 games, 0 faults.
- The full set of checks (257 suites, 82 min) passed 6573 of 6574. The one miss was a tablet timing check that passed when re-run alone. It did the same in build 198's run.

## Also
- The Galaxy Tab app and Mind It! TV app are build 199.
- The Mac app and the guides are build 195's (the next new Mac app and guides: build 200).
- Nothing was tried on real devices. Before Sunday, please do the 15-Minute Device Check (in the QC report) on your real laptop, TV and a couple of phones, including one Daily Double wager typed on the laptop while phones are connected.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
