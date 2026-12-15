# s5-docs2 diary (technical writer, Sprint 5 wave 3 docs)

Branch s5-docs2 from origin/sprint-5 (c47b747). Docs only; generic wording; no push of the repo.

## Done
- PROXMOX_SETUP 13 and 14: grants are in addition to tier roles and MCPNodeAudit; node ACL line added to the
  backup and clone examples; why (busy check sees other users' tasks only with Sys.Audit on the node); section 14
  SDN.Use at /, /sdn, /sdn/zones is refused and the zone warning can also print (checked by running
  check_privileges on a fake permissions answer: refuse plus zone warn appear together when the grant is expanded).
- Guest agent wording (setup 13, TOOLS, CHANGELOG limits): freeze/thaw observed on both versions; PVE 9 clock step
  stays conditional. Backlog item 21 closed with that note and the 700+ reads.
- TOOLS: volume name with a space is [unrecognised]; clone number held by a hidden guest gives the same answer.
- CHANGELOG 1.2.0: Tested on rewritten; Known limits (Sys.Audit busy check, guest agent, space, PBS); Documented bullet.
  Additive new bullets, so the developer's lines merge without conflict.
- TEST_REPORT: wave-3 section (node types first, results, three findings and disposition); older section pointers.

## Not done / not verifiable
- pveum commands cannot run here (no Proxmox); the new node ACL line has the same form as section 6 lines that ran
  live unchanged.
- TOOLS.md Privilege line and check-4 sentence for pve_create_backup (ruling 1.7) and the error-list entry were not in
  my list; left for the developer to avoid conflicts. The code branch had no commits when I looked.

## Mood
Steady. Lesson: verify the SDN claim by running the checker rather than trusting the lab line; it took one script.
