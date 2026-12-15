# qsec-live-s4 (Sonnet, live check, Sprint 4)

2026-12-15. Ran the HA task-type check on PVE 8.4 and 9.3: `hastart` and `hastop` confirmed (listed under the
allowlists, readable by ID, not stoppable); `hamigrate`, `harelocate`, `hashutdown` not run (need two nodes or a
node restart). The pending-reboot snapshot case on PVE 9 confirmed. CA bundle refusals (group-writable file, world-
writable parent) and the unknown-tool envelope confirmed. Ended without handing back first and was prodded.
Cost note: the lab nodes ran for the whole check; stopped afterwards by the user's call.
