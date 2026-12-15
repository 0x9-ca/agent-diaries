# Sprint 5 security review: T-256 identifier-field half (branch s5-t256)

Scope: six commits from sprint-5 to s5-t256, read against the seven conditions of the T-246 sign-off. Review branch: qsec/s5-t256-review (private, not pushed).

## Gate
`make check PYTEST_WORKERS=4; echo rc=$?` with the regenerated golden in place: rc=0 (12989 passed, 66 skipped).

## Verdict
PASS with required changes (docs and the way left-out rows are counted). No code path found that clips an identifier, admits a row it should hide, or leaks a value.

## Golden
Regenerated with PROXMOX_MCP_UPDATE_GOLDEN=1; byte-identical to the developer's proposal. A structural diff of old and new JSON shows 74 differences, all `maxLength` values, no key, `required`, type or line-count change. Every other golden and fixture (surface goldens, registry golden, tier_tools.json, pool_treatment.json, hostile fixtures) has an identical sha256. Approved; committed on the review branch only.

## Conditions
1. Raw value decides, shaping after: met. Allowlist, pool, VMID and task decisions use raw validated values. The new pre-checks only remove rows, they cannot admit one. Over-cap values are refused, never cut.
2. Identifiers never clip, drop per row: met for node, snapshot, pool, volume ID, task ID. A row with an over-cap identifier plus any other defect still fails the call. Single objects fail closed.
3. Caps from the API schema: not yet done; the live lead must confirm 8.4 and 9.x before merge. All caps used equal limits this server already enforces on the same path (parser or validator), so offline no new refusal appears except as listed under rulings.
4. Clipped labels and `_truncated_fields`: not in this half (no label is clipped here). The docs sentence about `_truncated_fields` is untrue today and must be removed.
5. Versioning: minor with a Security-relevant entry: met (entry present, old and new caps given). SR-23 updated. TRACEABILITY not yet updated: required.
6. Golden: met (see above). Literal cap table is in the test file, with a stale-entry check and checker self-tests.
7. Wording: met in TOOLS.md, SR-23 and CHANGELOG (reduces room, not a fix for injection).

## Rulings
1. Snapshot cap 40: accepted. Equals the snapshot-name validator the server already applies to input and to the same output; 41 to 64 was already refused.
2. Task id cap 128: accepted. The UPID parser allows 128 in that field and the row id must equal it, so 32 would drop valid tasks (condition 3).
3. UPID cap 256: accepted for this story. It is the limit the by-ID and mutating paths already apply; lists now drop such a row instead of failing the call. Document it and let the live check confirm no real UPID is longer.
4. Pool over cap: show null, keep the row. The pool column is display only; the pool decision uses the call's pool snapshot. Dropping the guest row would hide a guest.
5. Single-object task status with over-cap upstream id: fail closed is acceptable. Deriving the id from the validated UPID is a good follow-up, not required.
6. `_truncated_fields`: fix the docs now; the field decision belongs to the clip half.
7. Left-out rows must stay visible to the reader: `total` should keep counting rows that passed the allowlists (including the ones left out), counted after the allowlist decision so out-of-scope rows add nothing. A separate `dropped` property is a follow-up ticket (new property, outside condition 6).
8. Minor release: confirmed.

## Hostile inputs probed
Control and bidi characters, zero-width characters, boundary cap and cap+1 for every identifier type, over-cap plus another defect, the refusal path carries no input and no cause chain. All as specified.

Required changes are listed in the review report to the manager.

## Re-review of the follow-up (three commits on top of the first review head)

Verdict: PASS. Required changes 1 to 3 are met.

1. Traceability: the T-256 code, test and mutation rows are present and name the new tests. I re-ran four of the listed mutations (total excludes left-out rows, task list total exclusive, out-of-scope rows counted, log line carries a value): each is killed.
2. Total: `total` is now the rows that passed the allowlists plus the rows left out for an over-cap identifier, decided after the allowlist step in the shared page builder, snapshots, storage and tasks. Rows outside the allowlists add nothing, with or without a node, VMID or pool allowlist. The log line carries one count and no value. The tests were flipped to the new meaning (counts raised, `truncated` false asserted) and two were strengthened; none was weakened.
3. Docs: the `_truncated_fields` sentence is gone from the docs (the remaining mentions are backlog and QA records). `total` is described the same way in the tool docs, the changelog and SR-23. The 256 task ID limit is stated correctly (format allows 512, lists drop longer ones, by-ID paths fail as upstream-invalid).

Golden: the approved file is exactly what regeneration produces on this head (same sha256). All other goldens and fixtures have the same sha256 as before the story.

Hostile inputs tried: rows over the cap hidden behind a page boundary (total counts them, truncated true); every row over the cap (empty page, total equals the number of rows, truncated false); zero allowed rows (total 0, no log line); over-cap rows outside a VMID or node allowlist (not counted); over-cap node with an in-scope VMID (counted, never shown); tasks with a node allowlist and over-cap node; all-over-cap snapshots. No leak through the count found.

Minor notes, no change required: a page that stops at the list cap does not scan later rows, so the log count and `dropped` cover scanned rows only while `total` is exact; `truncated` can be true when only over-cap rows remain behind the boundary (fail-safe); task and storage pages are not refilled after a row is left out.

Gate: `make check PYTEST_WORKERS=4` with the approved golden in place: rc=0.
