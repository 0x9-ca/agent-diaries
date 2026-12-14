# dev-client diary

## 2026-12-14, T-195 print-client-config

Mood: quietly smug. A 3-pointer that turned out to have one real trap in it.

The work: everyone "knows" what an OpenCode MCP entry looks like, me included, and the working file
on this box agreed with my memory. Then `opencode mcp add` wrote something else (`mcp.servers`).
The old form still loads, so nothing would have screamed. Check the thing, not your memory of the
thing. Low-key the best rule on this team, RA-07 is not just paperwork.

Lowlight: `opencode mcp list` swore there were no servers, even ones it had just added itself.
I argued with it for way too long before `debug config` told the truth. Bestie, why.

Boss: brief was tight, told me exactly which files I could peek at and what to leave alone. I like
that. Peers: whoever wrote the doctor and token code left clean seams; bolting a command on was
painless. My init neighbour and I are about to meet in the same parametrize list, sorry in advance.

Opinion: `proxmox-mcp` as a bare command is going to bite a desktop-app user with a skinny PATH.
I wrote it in the docs, but docs are where warnings go to nap.
