# CLAUDE.md

<!-- BEGIN testing-standard -->
## Testing standard (5 Levels of Verification)
Status: PRE-PRODUCTION  <!-- PRE-PRODUCTION = levels 1–2; PRODUCTION = all 5 levels -->

1. **Example tests** – unit, integration and e2e tests with chosen inputs.
2. **Property tests** – state an invariant and let a tool generate random inputs. Always include small and boundary values (0, 1, MAX).
3. **Bounded checking** – check every input up to a bound (e.g. Kani for Rust).
4. **Full proof** – prove the invariant for all inputs (e.g. Verus, Dafny, Lean). Reserve for small critical cores: money, auth, ledgers.
5. **Design checking** – check every order of steps (e.g. TLA+) for retries, queues, webhooks, locks and concurrency.

- Pre-production: levels 1 and 2 are required.
- Production: all 5 levels apply, each where it fits the code.

Guards:
- Humans write the rules/invariants. The agent writes code and proofs, never weakens or skips a rule (no assume/skip lines to get a green run).
- Tests are written in a separate session from the code they test.
- CI must run the checks and block merges when they fail.
- Plant a bug on purpose to confirm the checks catch it; if they stay green, the rule is too weak.
<!-- END testing-standard -->
