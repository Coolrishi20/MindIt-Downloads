**Mind It! v1.69 · Build 203** · 1 January 2027

Marking an answer is quicker, and scrolling inside a window no longer moves the page behind it.

## What changed
- **Correct and Wrong respond faster.** One tap on Correct used to draw the whole screen four times; now it draws twice. Wrong draws once instead of twice. On the build machine slowed to a quarter of its speed, Correct went from 314 to 184 ms and Wrong from 225 to 145 ms. What you see and hear is the same, except that the "Back to the Board" card now finishes its short slide-in.
- **Scrolling stays in its window.** When you reached the end of a long window, such as Player Profiles or the Question Database, the page behind it started to move. Now it stays still.
- **Pulling down should no longer reload the page** on players' phones and the phone remote.
- **Newer Electron** in the Windows app: 45.8.3.

## Good to know
- No rule, timer, score, sound, screen layout or save format changed.
- Update App works as before. The first open after an update unpacks once, then later opens are quick.

## Checks
- Full run on the final page: 6628 of 6629 checks passed in the four-group run, and the suite with a failed check (`fix195`, a tap held on the tablet while an update arrives) passed 19/19 alone, then again in three repeats. It failed the same way on the busy build machine in the full runs of builds 198, 199, 200 and 202.
- A first full run found two faults of this build, both fixed before release: the "This Game Isn't Completely Saved" warning only appeared at the next tap, and on the TV a team's new place flipped after 0.25 s instead of 1.8 s. Build 202 has neither.
- 17 new checks for this build: 17/17. Build 202 fails the 5 that cover the changes.
- The same taps were played on builds 202 and 203 side by side, with the Audience window open: 15 short games with right and wrong answers, passes, Undo, Phoenix and wager questions, with 4 and 10 teams. Scores, sounds and everything on both screens matched; the only differences were from the "Back to the Board" card's slide-in.
- The Windows app, the Galaxy Tab app and the web page all carry the exact page that was tested. Both Android apps are signed with the original key.
- The stress test and the 60-minute soak were not run: they are done every 5th build (next: 205). The Mac app and the guides are build 200's.
- **Nothing was tried on real devices.** The pull-down change was checked in the page's settings, not by pulling on a phone.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
