# s5-flake (dev, Sprint 5)

- Flake: the Authorization masking fuzz test asserted the value was absent from the whole output; a value such as 'Authoriz' occurs in the header name. Same class as 7e5952d.
- Fix: assert only on the text after the fixed prefix (and between fixed wording for the PVE token test); explicit @example collisions added. Mutation (masking removed) fails both tests on ordinary values.
- Same pattern also fixed in the PVE token test (secret could match 'PVEAPIToken' / 'to the node').
- Listed, not changed: tests/fuzz/test_fuzz_scope.py secret-intake refusal test (value not in the fixed refusal text), very low odds.
- Branch s5-flake, commit d84511b, not pushed.
