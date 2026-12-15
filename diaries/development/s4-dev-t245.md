# s4-t245 (T-245) developer diary
- ca_exposure moved to src/proxmox_mcp/capath.py (cli.files re-exports): tls.py cannot import the cli package (circular, and the server must not load it).
- tls._load_ca_bundle refuses via ca_exposure (TLSError, exit 5). Doctor's D-09 warning became a failure (build_ssl_context fails first); the old warn branch was removed.
- Rule is ca_exposure's, wider than the plan: also directories above (world-writable, other owner). Group/other write on the file, owner not euid/root.
- Tests need umask 022 (autouse fixture) since the new check fails on umask 002 files.
- Mutants run: 0o020-only, 0o002-only, owner without root, root only, check dropped: all caught.
