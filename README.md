# Director of Football (DOF) – Bosman Edition Editor
**Public Beta 0.9.0 · MR_Punk · 30 December 2026**

An independent, free, browser-based save game editor for CM 01/02 Bosman Edition. No installation, executables, or account required. Saves are processed in the browser; the editor exports a separate file. This is not the official Bosman Editor.

## Start here
1. Extract the ZIP. Open `index.html` in a desktop browser.
2. In Bosman Edition, save an **uncompressed** copy of your career. Keep a separate backup.
3. Select **Open save** in DOF, then choose your .sav.
4. Search players or clubs, select a record, edit its values and click **Apply changes**. Check the change log.
5. Select **Export .sav**. Load the separately named edited file in-game and verify your changes. Do not replace your original until you know the edited career works.

This GitHub-ready package uses `index.html` as its entry point. For an offline copy, download that HTML file and open it directly. The same HTML can be hosted on a static web server or GitHub Pages. The mobile layout and file picker are included, but physical iPhone testing is outstanding.

## Compatibility
- Tested structurally against uncompressed **Bosman Edition 0.9.0 and 0.9.5, schema version 1** saves. Editor-side testing is not equivalent to in-game confirmation.
- Other Bosman versions using schema 1 are unverified and require confirmation. Other schemas, missing schema markers, compressed saves and original non-Bosman CM 01/02 saves are not supported.
- A structurally valid save may still behave differently in-game; test on a disposable copy. Large saves may use significant browser memory.
- For a first-time unedited save, DOF creates the Bosman edited marker on export after changes. This was tested with a synthetic unedited-layout fixture, not a fresh independent in-game career.

## DOF Rating (DOFR)
- Independent current and potential percentages: technical 40%, mental 20%, physical 20%, hidden performance 15%, position and footedness 5%. Adjust the group weights (must sum to 100). The browser remembers settings when local storage is available.
- Uses the game-relative attribute conversion, with an explicit 15% signed-intrinsic component for relative attributes, and contextual role weights. Position proficiency also scales the score. The best standard position is selected from proficient roles; specialist roles have separate scores.
- Potential projects current attributes at saved PA in the same role; unknown or inconsistent PA is left blank. Not a prediction of actual growth or a reverse-engineered match engine rating.
- Sort by DOFR on the Players, Clubs, Scout, Development and squad tables. Club score is the mean of all current squad members, not first XI strength. Hidden gems shortcut searches CA up to 150 and DOFR at least 65%. Scout exports include percentages and assessed role.
- Rating changes are read-only and do not modify or mark the save.

## Features
- Sortable player and club directories, national squad tables, scouting and comparison results.
- Player and staff profiles, CA/PA, reputation, positions, nationality, signed intrinsic ratings, and individual Min/Max controls.
- Fitness, injury, morale, hidden attributes, bulk presets, role-based Monster/Wonderkid development and academy upgrades.
- Club finances, facilities, stadiums, board attributes, squad editing and player preferences.
- Contracts and release clauses; experimental domestic transfers and loans, repurposing existing player records, national team selection and dual management.
- Advanced scouting, CSV export, development tracking, past transfer ledger and archived club honours.
- Undo, change logs, integrity checks and diagnostic export.

See KNOWN-ISSUES.md before using advanced changes. See CREDITS.md and NOTICE.md for attribution and distribution considerations.

## Reporting issues
Use the project's GitHub Issues or the Champ Man forum development thread. Include the DOF version, Bosman version, browser/OS, steps, expected and observed result, and whether the edited save loads in-game. A diagnostic report is available in Validate. Do not share personal or valuable career files publicly without checking their contents.
