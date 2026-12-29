# Chemical Reaction Engineering — Android app content feed

This repository is the auto-update feed for Praise's Chemical Reaction
Engineering Android app (same pattern as the Damina Bible study app).

- `app/version.json` — newest published content version.
- `app/content.html` — the whole course in one self-contained file: all 30
  lessons, Sim Lab, calculators, 90 worked examples, 134 solved questions, 32 derivations, the
  Exam Playbook, Exam Room, exam-readiness dashboard, global search and revision queue. It works fully offline.

The installed app checks `app/version.json` whenever it opens with internet
and downloads `app/content.html` by itself when a newer version is published.
No reinstalling, and the student's progress never leaves the phone.

To publish an update: rebuild the site, run `make_content.py` with the
version bumped, and push the new `app/content.html` + `app/version.json`.
