**Mind It! v1.69 · Build 196** · 4 December 2026

The players' phones, the laptop's Update App panel, the Galaxy Tab held sideways, and a steadier recovery after a crash.

## Players' phones
- **End of the night:** the pinned place card no longer covers ⬇ Save Picture on small phones. The picture already shows the team's place and score.
- **After Mastermind It!:** phones used to stay on "Wager Submitted… Wagers are closed" (and the answer box) through the standings, awards, winner and The Rascala!. Once the game moves on, they now show **Mastermind It! Is Done** with the team's wager, place, score and the gap, then "Eyes on the TV for the Rest of the Night."
- **The team's other phones:** "Another Phone on Your Team Sent the Wager." now says where the Mastermind It! answer goes in, or that it is locked in on that phone.
- **One score on screen:** while the place card shows, the top strip keeps the team name and the timer and leaves out the place and score.
- **Small fixes:** "Change Team Code" and "Connected" are bigger and easier to tap; the buzzer says "Buzz In"; a long team name gets three lines at the end of the night.

## Update App on the laptop
- **Close** is now a small outlined button on the right, under a thin line, instead of a full-width gold button right under Download. **Download** keeps the keyboard focus.
- The whole panel is in sentence case (your choice A), including "⟳ Check for updates".
- The Galaxy Tab's update card and tile were checked and are unchanged.

## Galaxy Tab held sideways
- **Correct / Wrong Answer / Pass** and the timer are pinned to the bottom of the question column, so they are always on screen.
- Correct and Wrong show the points ("+₯800", "−₯800 · Passes On"), as when the tablet is upright.
- **Mastermind It!:** the question comes first, then the marking rows, then Reveal All.
- **Held upright (how you use it):** unchanged. The full test run caught that the new sideways code also took away the space under the page when the tablet is upright, so the pinned next step could cover the last score row. That was fixed before release.

## Steadier
- **After a crash or a power cut** the laptop could forget that the Galaxy Tab had taken over the game: the page's last few seconds of saves can be lost, and with them that note. The laptop app now keeps the note in its own file and asks the tablet when it starts again, so phones that wake up are sent to the tablet.
- **💾 Save Picture** (the Season Finale) says "⏳ Saving…" while the picture is drawn, so it isn't tapped twice.

## Checks
- A new check (fix196, 24 checks) covers the phones, the Update App panel, the sideways tablet and the crash recovery. It passes 24 of 24.
- The checks that needed a second try in the build 195 run were looked at for a fault in the app first (two were real, fixed above); the others now wait until the screen is ready instead of a fixed time.
- Full test run on the released page: 6,536 of 6,536 checks passed (3 suites on their second try, timing under load; details in the QC report).

## Also
- The Galaxy Tab app and Mind It! TV app are build 196.
- The laptop app moves to Electron 45.6.1 (from 45.5.0), the newest version.
- The Mac app and the guides are build 195's (the next new Mac app and guides: build 200).
- Nothing was tried on real devices. The 15-Minute Device Check (in the QC report) is for your own devices.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
