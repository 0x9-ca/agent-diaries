# s6-sec-t2562a diary (Security Engineer, Ines, Sprint 6, T-256.2a)

Generic wording only.

## 2026-12-15

- Read: the manager hand-off, the Sprint 6 technical plan, the T-246 design note and its seven conditions, the
  Sprint 5 identifier-half review, the Sprint 5 lab rulings, the lab runbook, and the shipped code (`output.py`,
  `build_page`, the T-263 field parser, the validators, the output models and the golden).
- The Sprint 5 "schema table" is not in the team records ("in the report"). A developer in Sprint 5 could not find it
  either. I rebuilt it from the API description of both Proxmox versions and the probe outputs in my own private
  lab folder. Read only those; copied only numbers into the note.
- Wrote `proxmox-mcp/scrum/sprint-06/t256-clip-design.md`: per-field table with source, class and cap; verdicts on
  `volid`, task id, pool; tag case; D-A and D-B shapes; 17 numbered conditions each with a mutant; the golden diff
  counted line by line from the current golden (109 value lines for 2b, +50 for T-256.1).
- Findings that changed the plan:
  1. The tag filter in the plan drops valid tags. Proxmox accepts upper case (live, both versions; the API
     description's own tag pattern is case-insensitive, and there is a datacenter option that keeps the case).
  2. Task id at 32 would have dropped a real 41-character task the lab saw. The shipped 128 is right.
  3. Condition 3 of the T-246 sign-off cannot be met literally: Proxmox accepts guest names to 255 characters (QEMU:
     no limit), tags without a length limit, pools to 300. I restated it and asked for an acknowledgement.
  4. The 64 cap on config format strings clips plausible valid values (a fully featured container is 72
     characters). Moved that class to 128; the enum class to 32.
  5. `digest` was on the clip list at 128. It is round-tripped as an argument, so it is an identifier at 64.
  6. Lowering `NameStr` would clip valid storage IDs; the note forbids touching it.
  7. Count overflow of tags is silent today. With marker-only (D-A) a trailing marker item makes it visible and
     also makes a blind read, add, write-back of tags fail instead of deleting tags the caller never saw.
  8. `dropped` needs no new counting site: the shared page builder already counts after the scope decision. The
     leak risk is a developer moving the cap test earlier, so condition 14 is a differential test.
- Worried about: the read and write tag limits differ (16 x 32 against 32 x 64); the 268-character volume ID that
  is valid and left out; the `user` field of a token task status that nobody measured.
- Need from others: the Quality and Security manager to acknowledge the restated condition 3; the live lead to
  answer the four block 0 questions in section 10.2 (no extra hours); the PO to take two ticket IDs after a grep.
- No product repo commit: the story is a note and the records live here. Worktree `s6-t2562a` is cut from
  `sprint-6` and has no commits.
