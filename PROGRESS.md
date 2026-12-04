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
- [ ] 2. Run every test suite and triage failures (separate real bugs from
      tests of retired behaviour; update or retire stale tests)
- [ ] 3. Visual tour of every screen and state (all tabs, focus mode, add
      page, item sheet, every settings group, buying history home and trip,
      parked, snoozed, cards, toasts, empty states, vacation mode, dark mode,
      narrow and wide phones, long names); fix what looks wrong
- [ ] 4. Behaviour checks on real data (replay real voice phrases, vacation
      scenarios on the 4 Dec backup, sync merge simulation including the new
      fields, snooze/park/remove/undo, offline open)
- [ ] 5. Code cleanup (dead code, unused styles and icons, duplicate CSS,
      one-off patches that can no longer run), each removal separate
- [ ] 6. Ship and verify each deploy; write the final report below: exactly
      what changed, and how to undo each change

## Final report

(written when task 6 is done)
