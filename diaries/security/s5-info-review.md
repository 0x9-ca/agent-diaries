# Sprint 5 security review: s5-info (unknown-tool audit record, remove_tool)

Scope: `git diff sprint-5..s5-info` (two commits). Read-only review on a private branch.

## Gate
`make check PYTEST_WORKERS=4; echo rc=$?` on the branch head: rc=0.

## Verdict
PASS. No High or Medium findings. Three Low/Info notes below.

## Checks
1. Unknown-tool audit record. The record is written with fixed tool and tier values
   ("unknown"), empty args and no target; the supplied name and arguments are never passed
   to the audit writer, the log or the envelope. The correlation id is created once and is
   shared by the log line, the audit record and the envelope. A failed audit write is caught
   (broad except), logged with the generic internal-error fields only, and the envelope is still
   returned. The refusal happens before the SDK call path, so no Proxmox request is made.
   Tests cover hostile names (control, escape, bidi, empty, real higher-tier name), a failing
   writer, and the no-request assertion.
2. remove_tool. The name is dropped from the registered set, after the SDK removal succeeds.
   A removed tool leaves the tool list (SDK) and answers as unknown (call gate). A higher-tier
   tool was never registered. Re-adding is blocked by the add_tool guard. The private tool manager
   remains outside the boundary, now stated in a comment.
3. Changed assertions. Both keep the no-request assertion (the fake's assert_no_requests);
   the tier test also keeps the no-confirmation and rate-limiter-unused checks. The empty-log
   assertion became "exactly one denied/unknown record per call, no tool name or argument in
   the line", which is a stricter statement about content. Not weakened.
4. Golden and fixture files: sha256 of every tests/security golden, tier_tools.json and
   pool_treatment.json is identical to sprint-5; none appear in the diff.
5. Docs match code (AUDIT_LOG outcome paragraph, ARCHITECTURE note, CHANGELOG, CONFIGURATION
   accepted-limit paragraph, backlog rows). No addresses or secrets; wording neutral.
   The audit-log consumer check: the repo has no log reader or schema of audit fields; the
   writer accepts any short string for tool and tier, and the tests parse the record with the
   value "unknown". The one other reader (leak check) scans raw text.

## Findings
- Low: docs/AUDIT_LOG.md field table (`tool`, `tier` row, line 36) still says the tier is
  `lifecycle` or `destructive`. Add "or `unknown` for an unregistered tool name".
- Info: every call to an unregistered name now writes one audit line and is not rate-limited,
  so a caller can grow the audit file at call speed. Same exposure as existing denial records
  for mutating tools; records are small and fixed-size. Note for operators if wanted.
- Info: the failed-audit-write path has no test that the stderr log line is free of the supplied
  name (the test checks the envelope only). The code path does not include it.
