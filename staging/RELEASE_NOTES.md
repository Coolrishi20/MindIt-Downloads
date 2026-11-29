**Mind It! v1.69 · Build 194** · 29 November 2026

Season standings show people again, and the Audience View is fixed for 5 teams and for big games.

## Season standings
You saw team names in the Season standings, though every team was one player. The cause was in your backup: on 15 November at 8:36 pm a quiz was started, one question was played (about a minute and a half), and then The Big Fat Quiz was started instead. That first quiz was saved later as an Online Mode night, with every score 0 and no players on its 7 teams. Each of those teams then counted as a person: 7 extra rows with 1 point each, all sharing the Grand Rascala, and three of them named after real players, so those people were listed twice.

Now:
- a night counts for the season only once at least 10 questions were played. Your 15 November quiz with one question no longer counts, so the season has 6 nights and 12 people;
- in Online Mode, a team with no player added whose name is one player's real name or nickname counts as that player;
- the Season standings (the card on the Audience View and the Season Finale) show real names. Nicknames stay on the rest of the online game, as before.

Nothing was deleted from your records. If you'd rather remove that 15 November quiz from Players & History too, open it in Historic Games and use Delete This Record.

## Audience View, 2 to 12 teams
Every main Audience View screen was checked with 2 to 12 teams, in Online Mode and Classic (about 340 pictures). Four things are fixed:
- **5 teams:** the team cards came out slightly too wide, so the fifth card dropped to a second row. That squeezed the board and the question card: the question text became tiny and the answer was cut off at the bottom. All five cards now sit on one row.
- **Mastermind It! reveal with 10 or more teams:** the hidden wagers ("? ? ?") broke onto two lines and the cards ran into the standings below. They now stay on one line, above the standings.
- **Rewind It! wheel with 9 to 12 teams:** the team cards grew tall and took half the screen, so the wheel and its prize table shrank. The cards now stay short, as with 7–8 teams, and the wheel and table stay big.
- **Season standings:** a long name next to the GRAND RASCALA tag was cut short. The tag now moves under the name.

The other screens were fine at every size: the lobby, board, question, answer, right and wrong answers, standings, the wager screens, the question and reveal of Mastermind It!, awards, The Rascala!, the podium and the Season standings. From 7 teams the team list moves to a column beside the board and question, as before.

## Checks
- A new check (fix194, 16 checks) covers the season (nights played, team names matched to players, real names, your 15 November case) and the four Audience View fixes. It passes 16 of 16 on build 194 and 4 of 16 on build 193.
- Full test run: see the QC report.

## Also
- The Galaxy Tab app and Mind It! TV app are build 194. The in-app update works as in build 177.
- The laptop app moves to Electron 45.5.0 (from 45.4.1), the newest version.
- The Mac app and the guides are build 190's (the next new Mac app and guides: build 195).
- Nothing was tried on real devices. The 15-Minute Device Check (in the QC report) is for your own devices.

## Updating the Galaxy Tab
Android may warn that the app could be harmful. That is Google Play Protect: it warns about apps installed from outside the Play Store that can update themselves. Tap the small arrow (**More details**), then **Install anyway**. This build asks for no new permissions.
