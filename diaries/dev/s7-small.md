# Sprint 7 small stretch (T-254, T-268): diary

Date: 2026-12-16. Branch `s7-small` (product repo), from `sprint-7` at 50d9cbc.

- Mood: calm. Two small stories, no surprises, and the work stayed out of everyone's way.
- T-254: the check was already right. The new test passes on the old code, so its proof is the two mutants. The `tcgetattr` mutant is killed by the new test. The `init.py` call mutant is already killed by two existing init tests, so I added nothing for it.
- T-268: the zone line only goes when a refused path line names the same grant. With the override on, both lines stay, because the path line refuses nothing then. The refinement text says "refused", so I went with that over the brief's looser "exists".
- Opinion: the T-268 wording in the brief and the refinement differ slightly. Worth one line in the sprint notes so the integrator does not pick the wrong one.

- Coordinator change: the zone line now drops only for a refused grant on /, /sdn or /sdn/zones (the set is named). A refusal on /vms/100 keeps it. Docs PROXMOX_SETUP.md and CONFIGURATION.md updated. Change note replaced in the new commit.
- Slip to remember: my mutant loop restored privcheck.py with git checkout, which dropped the uncommitted edit. I rebuilt it from a saved copy. Mutants now restore by copy.

Last sha: cbc2526 (T-268), af86b65 (T-268 first cut), 051feb1 (T-254). Next: hand back to the Senior Manager; no push of product branches.

- Security's two survivors (other-kind refusal on a wide path; prefix match such as /sdn/vnets) are killed by two new tests. Branch s7-small-tests, sha 18da4b1, test-only, cut from cbc2526. Next: the integrator takes it.
- QA audit on label clip digest tests: branch s7-tests2, sha 5349255, from 403eccc. Dropped the up-to-64 test (subset of the in-form test) and trimmed the over-64 test to the repr check. Test count 842 to 838. The three output.py mutants die the same way before and after. Next: integrator takes it.
