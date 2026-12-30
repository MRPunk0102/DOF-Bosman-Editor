# Known issues and test boundaries
This is a beta, not a stable editor. Always use a copy of a save.

- Testing so far: automated JavaScript checks using private Bosman 0.9.0 and 0.9.5 saves and a synthetic unedited layout. Editor export/reopen, exact undo, table sorting, schema validation and edited-marker insertion were checked. This is not full game-engine testing across different databases or careers.
- DOFR is an independent heuristic, not a validated match-engine formula. Current and projected percentages may not predict match results; projections assume PA is achieved and direct/hidden attributes remain unchanged. All-club and all-player rankings may take several seconds, particularly on mobile.
- Physical iPhone, iPad and broad browser/device testing remain outstanding.
- Immediate/future transfers, cancellation, domestic loans, player repurposing, national selection and dual management remain experimental. Some linked negotiations, clauses, competition eligibility or financial conditions are intentionally blocked or only partially decoded. Verify in-game over several game days and save again before continuing.
- Only domestic transfers/loans are supported through the editor; complex international moves, exchanges and future loans are not implemented.
- Repurposing preserves the existing player's ID and historical references. It does not create a new player record.
- Historical transfer and club-honours ledgers are read-only. Season-by-season appearances/goals, retirement, affiliations and discipline editing are not implemented.
- The database explorer and referee editor are not exposed in this beta.
- Intrinsic values are signed -128 to +127. Abilities and displayed ratings are linked by the game's relative formula; setting a visible rating is not the same as giving the maximum intrinsic value. Some ratings may be limited by CA or position.
- Original in-game saves are never overwritten by DOF; the user is responsible for retaining backups.
