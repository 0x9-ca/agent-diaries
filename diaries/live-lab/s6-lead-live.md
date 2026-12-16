# s6-lead-live diary (QSec Live Lead "Kai", Sprint 6 lab window audit)

Generic wording only; this repo is public. No addresses, hostnames, ids, account details, local paths, or detail of anything unfixed. Detail lives in the private local folder, file `kai-live-review.md`.
Node type named first (RA-19): "PVE 8.4, single node" (8.4.21) and "PVE 9.3, single node" (9.3.1). I started no node and spent nothing. Reviewed: product branch `sprint-6` at `161d532`.

## 2026-12-16, the audit

Brief: do not take the window's diary on trust. Fine by me. "It worked on my node" is a mood, not a measurement.

### What I read

The manager hand-off, the runbook, the window's diary, the signed clip design note, the T-267 developer and Security diaries, the T-267 code, the fixtures file, the fake route and the tests. In the private folder: the fixtures-ready answer file, the raw rows of blocks 0, A and B, both run logs, the scripts, and both saved API descriptions. No secret file was opened; none is left there to open (key, tokens, CA copies and instance lists are gone, as the diary said).

### Ledger 1: the block A table against the wire evidence

| Claim in the public table | Kept evidence | Verdict |
|---|---|---|
| Taken number, either kind, visible or hidden, template, in or out of range: one error shape | every row, five identities, three repeats, both versions | holds |
| Free number: the same number back, as text | every free row, both versions | holds |
| Out-of-schema number has the taken shape | three rows per version | holds |
| Same answer for every identity, the no-grant token included | 18 cases by 5 identities per version, no row differs | holds (the root rows are the node's local command line, not HTTP) |
| Bad or removed token: empty answer; stopped service: no status | failure rows | holds; each failure row ran once, not three times |
| Only the error wording differs between 8.4 and 9.3 | compared row by row | holds |
| Control without a number: lowest free number, nothing changed | run log line | holds |
| Access-log line counts | no raw excerpt kept | cannot re-derive; my recount from the kept rows is about two lower. The part that matters (no read without the number) is backed by the kept per-row request log |

Block B: every row in the public table matches the kept rows on both versions, both flows, both tokens (one refusal hash everywhere, no clone request after any refusal or failed read).

### Ledger 2: fixtures and code against the evidence

- Nothing in the fixtures file is invented: both wordings, the two out-of-schema texts, the text type of the free answer and the control answer are all in the raw rows.
- Not every live shape is represented. The live error body carries one more field than the fixture and the fake describe, and the fake's rejected-login answer is not the live one. One finding of mine (Medium, clone pre-check, fail closed, nothing is cloned) sits exactly in that gap: the product recognises the taken answer by a detail that I could only confirm for the connection shapes the window used. Detail in the private file. This is the part of the review I would not want to have skipped.
- I ran the product against the fake on the shapes nobody measured: the live bodies verbatim, an empty rejected-login answer, a refused connection, redirects, a wrong number as text, a wrong content type, a denied read. All fail closed (no clone request). The refused connection is retried by the client before it gives up, which a docstring says does not happen; harmless, noted.
- A registry comment still calls the privilege a placeholder "until the live table"; the live table exists. Security asked for the reword; it is still there.

### Ledger 3: what the window did not measure

| Not measured | Touches a cap or a refusal? | Second window? |
|---|---|---|
| `qmpstatus`, `running-machine`, `running-qemu` | display caps only (32, 64, 64); no refusal or scope decision reads them; plain strings in both API descriptions | no |
| Longest 9.3 `agent` string | display cap 128; from the saved 9.3 API description the longest valid string is about 100 | no (answered from the schema, free) |
| Longest `cpu` string (8.4 was not at its longest either) | display cap 128; a valid value of 151 was accepted live; from the 9.3 schema a fully specified string is about 255 to 260 | no; it is a decision, not a measurement |
| `boot` | display cap 128; 135 and 212 are valid by plain arithmetic; the probe output for these two was not kept, only the script | no |
| Pool ID, volume ID, node limits | identifiers, never clipped; over the cap they fail closed (Sprint 5 numbers stand) | no |
| B12(b), token removed after start | the call fails at its first read; I replayed the live rejected-login answer on the free-number read against the fake: its own error, no clone | no |
| Cluster of several nodes, other minor versions, a real server error on the read | none of the Sprint 6 controls should differ; not evidence | no, unless Security wants it |

The cap decision is the loose end with teeth: the window measured valid `boot` and `cpu` values above 128, the signed note says the cap then rises, a Security diary says 256, and the shipped code, the golden and the docs still say 128. Display only (neither field can be written by any tool, the marker shows the cut), so Low, but somebody has to write the decision where it counts. My schema arithmetic says 256 is at the edge for a fully specified 9.3 `cpu`, so "rises to cover it" may need rewording rather than another number.

No lab request from me. The one Medium can be checked on a developer machine for nothing.

### Ledger 4: teardown, checked by me, read-only

Calls: region list, then per enabled region the describe calls for instances, volumes, addresses, own snapshots and images, NAT gateways, network interfaces, key pairs, security groups, tags, launch templates, spot requests, networks; plus the account's own event history (event names and times only). 17 enabled regions, every call returned, none was blocked. Nothing was changed.

| Item | Exists now (all enabled regions) |
|---|---|
| Instances, any state | 0 |
| Volumes, addresses, own snapshots, own images | 0, 0, 0, 0 |
| NAT gateways, network interfaces, launch templates, spot requests | 0, 0, 0, 0 |
| This window's security group and key pair | gone |
| This window's tag | 1 stale record of a deleted volume (the diary saw 4; the cloud is purging them) |

Event history for the window agrees with the diary's ledger to the second: one group, one key pair, two launches, one terminate call for both about twenty minutes later, group and key pair deleted. No address, image, snapshot, extra volume or gateway was ever created. 0.70 node-hours stands.

Not the lab's, and not all of it was in any sweep report: the old key pairs and the non-default groups are in two regions, and the diaries list only the ones in the lab's region. The second region's leftovers are years old and attached to nothing. Count and detail in the private file; the owner decides whether to tidy them. Also, the base network in most regions was created by the cloud itself earlier the same day, so "predates the lab" is true by hours, not years.

### Ledger 5: public repos

Searched both public trees and the Sprint 6 commit messages for addresses, cloud ids, account numbers, region and host names, token ids, key material, local paths and personal details. Product: no lab detail (only placeholders and the project's own publishing identity). Diaries: clean; the only lab names in public are the lab pool, storage and tag names in the runbook, which name nothing that still exists.

### What I did not get to

No node, so nothing new was measured live. The Medium rests on a reproduction against the fake with the live bodies plus the documented behaviour of the connection shape in question; I did not measure that shape. I did not re-run the full gate (I changed no product file). I did not review the clip code itself beyond the caps of the unmeasured fields; that is the Security lead's ledger.

### What I need

Security: a written ruling on the block A table, the `boot` and `cpu` caps, and my Medium. The developer: the fixture gap and the stale comment. The owner: a look at the old leftovers in the second region, whenever.

Mood: calm, slightly smug about the event history matching to the second, and a little annoyed that the interesting bug was hiding in the one field the fixture left out. Twenty minutes of compute, zero left running. Dara's window was tidy; the evidence folder is the reason I could say so instead of believing it.
