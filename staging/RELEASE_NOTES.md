**Mind It! v1.69 · Build 201** · 24 December 2026

The four fixes from the visual audit: the Undo bar no longer covers buttons, Tonight's Awards fill the TV, a clearer Question Database note, and the champion's name on the phones keeps its capital. Also the newest laptop-app engine.

## What changed
- **The Undo bar and pop-up notes keep clear of every button.** On the laptop, after a **Wrong**, the Undo bar used to sit on **Pause Timer**, **+30 Sec** and **Time's Up** under the stage for 8 seconds, just as the next team's clock started. It now moves to the nearest free place. On the Galaxy Tab held upright, notes no longer land on **📺 Show TV Preview**.
- **Tonight's Awards fill the TV.** The award cards are centred and about 40% bigger, and each description gets three lines. With 10 teams the smallest text is now about 25 px on a 1920-wide TV (it was 18).
- **A clearer Question Database note.** "📚 120 Got New Media" now reads "📚 120 Questions in Your Database Got New Pictures or Sounds", or "📚 8 New Questions Added · 120 Got New Pictures or Sounds" when both happen.
- **The champion's name on the phones** keeps its capital: "👑 The Magnificent…" (it showed "👑 the Magnificent…"). The same slip is fixed on the end-of-night card, "😼 The Rascala!", and on any label that starts with an emoji.
- **The laptop app runs on Electron 45.8.2** (from 45.8.1) with ws 8.23.4, the newest versions.

## Checks
- **Full test run on the final page: 6,603 of 6,603 checks passed.** Three of the 259 test suites (`fix195`, `fix151`, `fix151a`) needed a second try while the machine was busy. An earlier run found two mistakes in this build's new placement code; both were fixed before this run.
- 12 new checks for this build, all passed.
- The Windows app, the Galaxy Tab app and the web page all carry the exact page that was tested. Both Android apps are signed with the original key.
- The stress test and the 60-minute soak were not run: they are done every 5th build (next: 205). The Mac app and the guides are build 200's.
- **Nothing was tried on real devices.** Please score one **Wrong** on your laptop before a quiz and check that the timer buttons stay free.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
