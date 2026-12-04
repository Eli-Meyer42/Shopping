# Progress: full check-up of the Shopping app

Requested 4 Dec 2026: test everything, organise, clean up, check that every
screen looks and behaves as it should. Changes that seem worthwhile may be
made, each one reversible (its own commit, so `git revert` undoes it), and
listed exactly in the final report. If nothing specific is worth changing,
change nothing.

Each finished task is committed and pushed, and this file is updated with it.

## Tasks

- [x] 1. Fix history not reaching GitHub on the trip — Build 42
  - Cause: the "is a history send due?" rule waited 20 minutes after
    *anything* reached GitHub, and the daily backup (sent the moment the app
    connects) counted, so the first open of each day skipped the history.
    No history has arrived since 30 Nov; backups have.
  - Fix: history has its own clock; it is sent right after the app catches up
    with the cloud (with the backup) and on returning from the background;
    uploads give up after 30 s; a send stuck over 45 s no longer blocks the
    next; the main screen warns if history hasn't arrived for 2 days.
  - Tests: b42.js (new, 7 checks, fails on Build 41, passes on 42); hist.js
    updated (one more upload at opening is expected; expiry date no longer
    hard-coded in the past).
- [x] 2. Run every test suite and triage failures
  - Suites now live in the private repo Eli-Meyer42/shopping-logs under
    tests/ (run-all.sh runs everything); one-off debug scripts left out.
  - 24 of 28 passed first time. The 4 failures were all the tests, not the
    app: two checked expired questions (they last 7 days, the fixture's were
    9.6 days old), one expected the old store name "Kosher market", one
    checked Build 22's one-off repairs, which later builds changed on purpose
    (moved to tests/shopping/retired/).
- [x] 3. Visual tour of every screen and state (all tabs, focus mode, add
      page, item sheet, every settings group, buying history home and trip,
      parked, snoozed, cards, toasts, empty states, vacation mode, dark mode,
      narrow and wide phones, long names); fix what looks wrong
  - Done at 384 px with the 4 Dec backup: 28 screens, no page errors.
  - Fixed in Build 43: vacation bar on one line; ✓ kept beside "Groceries"
    on question cards; "8.84 days" now whole days; a message no longer sits
    over a sheet that has just opened; empty-list wording no longer points
    to the removed add box; no "Empty cart" when the cart is empty and no
    cart section on an empty list; foot line no longer repeats "Nothing".
  - Also checked at 320, 360, 412 and 430 px: no sideways overflow on any
    screen, no page errors. Only blemish: at 320 px long names in Buying
    history break mid-word (his phone is 384, where it doesn't happen).
- [x] 4. Behaviour checks on real data
  - New suite tests/shopping/trip.js runs the whole trip on the 4 Dec
    backup: adding while away, no doubling of Ribena, "Publix paper towels"
    saved for home, ticking in Israel (kept in the Israel history, home
    history and aisle learning untouched), cart emptying itself the next
    day, no false sync notices, coming home with all 13 home items, 11
    parked and 4 snoozed exactly as they were. All pass.
  - Real voice phrases (replay.js), 8000-history sync simulation, offline
    opening, snooze/park/remove/undo suites: all pass.
  - Noted, by design: no Shop button while away (Israel is the only store
    shown, so there is nothing to narrow to).
- [x] 5. Code cleanup — Build 44
  - Removed: the switched-off copy of the activity log to Firebase (off
    since Build 19 for privacy; the log goes to the private GitHub repo),
    the unused eye icon, an unused date helper, and two unused CSS rules.
  - Kept on purpose: the one-off repairs (all have run on the phone, but
    they would bring an old backup up to date if one were restored); the
    old colour palette under the new look (merging them would rewrite most
    of the styles for no visible change).
  - All 28 suites pass (one test updated for Build 43's non-breaking space).
- [ ] 6. Ship and verify each deploy; write the final report below: exactly
      what changed, and how to undo each change

## Final report

(written when task 6 is done)
