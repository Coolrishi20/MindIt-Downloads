**Mind It! v1.69 · Build 197** · 10 December 2026

A code audit with fixes, the newest laptop app engine, and a lighter laptop during a Teams call.

## Running alongside a Teams call
- **Turn on 📹 Video Call (🎬 Audience View ▾) when you host on Teams.** It already stops every looping effect on the shared picture (the light strips, the glow around the team in play, the Rascala! cat's rocking). On the test machine, the drawing work while the board is showing fell from about a quarter of one processor core to about 2%. Teams then also has less movement to send.
- **The spinning logo** on the Audience pre-game screen used to redraw the whole logo 60 times a second. Its two rings now turn as separate layers, which costs less, and the logo looks the same (checked picture by picture).
- These figures come from the build machine, which has no graphics chip, so it draws everything in software. A real laptop does this work far more cheaply. Nothing was measured on your laptop.

## Fixed (found in the audit)
- **⏸ Setup during Mastermind It!:** pausing in the middle of the final made the phones show "Mastermind It! Is Done", and a wager sent during the pause was turned away (a build 196 slip). A pause now counts as the final still going.
- **Galaxy Tab keeping connections alive:** since build 190 the tablet's server had stopped checking its link connections, so a remote or phone link that dropped without saying goodbye stayed open. It checks them every 15 seconds again and closes the dead ones.
- **Galaxy Tab ↶ Undo:** the 8-second Undo bar after a score didn't show when the new score had the same words as an earlier one ("Falcons +200" twice). It always shows now.
- **Galaxy Tab's server, steadier on a busy Wi-Fi:** a request that never finishes is closed after 30 seconds, at most 300 connections at once, and a pause after a network error so it can't spin.
- **Audience screens:** at most 12 TVs, and 4 from one device, on both the laptop and the Galaxy Tab. A device opening hundreds was sent the whole picture each time.
- **The laptop's server:**
  - It checks that a request from this computer really comes from the app's own page. This blocks a trick known as DNS rebinding.
  - The tablet's "the quiz moved" note only accepts addresses on your own network.
  - The lists a phone can grow are capped: 20 devices per team, and 200 early buzzes and refused answers.
  - The trusted-tablet file is written safely, with a backup copy.

## Upgrades
- The laptop app moves to **Electron 45.7.0** (from 45.6.1), the newest version.
- The laptop app's **ws** part moves to 8.23.2, which fixes a known way to overload it. No known problems are left in what the laptop app ships. Eleven notices remain in the tools that only build the installer, which never run on your laptop.

## Checks
- New check **fix197** covers the pause during Mastermind It!, the logo, the tablet's Undo bar and the laptop server's limits. It runs on the real laptop app and passed 17 of 17.
- New check **fix197s** covers the Galaxy Tab's server: keep-alive, closing dead connections, the screen limit and slow requests. It passed 8 of 8.
- Full test run on the released page: 6,576 of 6,582 checks passed in the full run (255 suites). Two suites passed on a second try (timing under load). Two checked for the build 197 Galaxy Tab app before it was built and passed once it was. One caught a real fault in a build 197 change to the tablet's connections, which was taken back before release.

## Also
- The Galaxy Tab app and Mind It! TV app are build 197.
- The Mac app and the guides are build 195's (the next new Mac app and guides: build 200).
- Nothing was tried on real devices. The 15-Minute Device Check (in the QC report) is for your own devices.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
