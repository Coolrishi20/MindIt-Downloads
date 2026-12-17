**Mind It! v1.69 · Build 200** · 17 December 2026

Loading an Excel quiz on the laptop is now sturdier: the app opens your laptop's own Open window, and you can drag a quiz file onto Mind It!. Also the newest laptop-app engine, a new Mac app, new guides, and the long stress checks.

## Loading a quiz on the laptop
Before your last quiz, clicking the button to load your Excel quiz didn't open anything on your laptop. I couldn't make that happen on the build machine, where the same buttons always worked, so this build changes how the laptop app opens the file box:
- **📄 Load an Excel quiz**, the Question Database's **⬆ Import Template → Choose File…**, **⬆ Import Mastermind It! Questions** and **Choose Backup File…** now ask the laptop app to open the **Open** window itself. It belongs to the Mind It! window, so it always comes up in front, also when Mind It! is full screen. What happens after you pick the file is as before.
- **Drag a quiz file onto Mind It! to load it.** An Excel quiz (.xlsx), a CSV or a backup (.json) dropped anywhere on the Main Menu, **Prepare Tonight's Quiz** or **Setup** loads just as if you had picked it. A backup still asks before it replaces your quiz. During a game a dropped file isn't loaded: a note says to load it from Setup.
- If the laptop app can't open its Open window, the old file box is tried instead. Pictures, sounds and videos keep the old file box.
- *Tried on the Linux build of the laptop app with Windows' Open window stood in for; not yet tried on a Windows laptop.*

## Also in this build (every 5th build)
- **The laptop app runs on Electron 45.8.1** (from 45.7.0) and its phone-connection part ws 8.23.3, the newest versions.
- **The Mac app** is new (build 200). Open it as before: **System Settings → Privacy & Security → Open Anyway** the first time.
- **The guides** are updated for builds 196–200: loading a quiz (200), the lighter shared screen (197–199), the Daily Double fix (199), the phones and the Galaxy Tab held sideways (196).
- **The stress checks and the 60-minute soak** ran again (see the QC report).

## Checks
- **New check `fix200`** on the laptop app: 14 of 14. It covers the Open window for Excel quizzes, templates and backups; Cancel; a too-big file; falling back to the old box; drop to load; and a drop during a game.
- **Full test run:** 258 suites, 6578 of 6580 checks. The one tablet timing check that misses under load passed alone, as in the last three builds. Two other checks were fixed: they were wrong, not the app.
- **Stress phases and the 60-minute soak:** all passed (soak 15 of 15, 3 whole games, 10 phones, 0 false disconnects).
- **Both Android apps** are signed with your original key. The Windows app carries both Android apps, and its parts join back to the same file.
- **Not tried on real devices.** Windows' Open window couldn't run here. Please load your quiz once with **📄 Load an Excel quiz**, and drag it onto the window once, before your next quiz night.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
