# Verification

Baseline `6ed0255`, broad candidate `d2a1b39`, narrowed candidate `d4f8fc3` and restored illustration source `e8c6454`. The checkout and clean clone are on Windows, with Python 3.13.7, pytest 9.0.3, PyYAML 6.0.2 and Node 24.8.0.

## Structural commands

| Command or group | Baseline exit | Candidate exit | Scope |
|---|---:|---:|---|
| `python -X utf8 scripts/validate_engine.py --baseline tests/quality-baseline.json` | 1 | 0 clean | 109/109 skills and 51 slop rules on both revisions. The stale portability exception accounted for the clean baseline failure. The original worktree also exceeds the file limit. |
| `python -X utf8 scripts/routing_smoke_test.py --min-rank1 92 --lint-fixtures` | 0 | 0 | Lexical proxy with 106 fixtures, 95% at rank 1, 100% at rank 3, 55/55 owned negatives, 1 unassessed and 0 lint findings. |
| `python -X utf8 scripts/validate_route_existence.py` | 0 | 0 | 0 findings. |
| `python -X utf8 scripts/validate_portability.py` | 1 | 0 | One stale exception at baseline, including in a clean clone. The newly added synthetic path in a second disposable candidate clone still trips the gate (exit 1, correctly identified file and line). |
| `python -X utf8 scripts/validate_cross_engine_routes.py` with the active workspace root | 0 | 0 | 0 findings across declared handoffs in this workspace. |
| `python -X utf8 scripts/validate_design_delivery_evidence.py tests/fixtures/design-delivery/manifest.json` | 0 | 0 | File valid, delivery `CONDITIONAL`. Generation, reopen, render, visual QA and accessibility are `NOT_ASSESSED` for this fixture. |
| `python -X utf8 scripts/validate_token_example.py` on the canonical example and house-style pack (generic) | 0, 0 | 0, 0 | Complete packs, 0 findings. |
| Same token validator on `measured-style-pack/examples/tokens-from-pack.json`, canonical and generic | 1, 1 | 1, 1 | Existing documented failures, 17 and 14 findings respectively. Uses a seed fragment. |
| `python -X utf8 scripts/validate_design_catalog.py data/design-catalog.json` | 0 | 0 | 0 stale entries as of 29 November 2026. |
| `python -X utf8 scripts/check_file_count.py . --mode checkout` and `--mode package` | 1, 0 worktree | 0, 0 clean | Original worktree 6,798 checkout and 2,089 package. Clean baseline clone counted 1,363 checkout entries. Clean candidate counted 1,399 checkout and 1,361 package entries. Counts depend on generated files present when run. |
| `node scripts/generate-plugin-manifest.js --engine . --check` | 1 worktree, 0 clean | 0 clean | Clean comparison passed. Candidate manifest regenerated with exit 0, rechecked with exit 0 and matched the committed file exactly at 109 skills. |
| `python -X utf8 -m pytest -q -p no:cacheprovider` | 1 | 0 | 200 passed with one stale-exception failure at baseline. Candidate passed all 201, including the no-book-extractions guard. |
| `node tools/slop-detector/cli.mjs --validate-registry` and `--doctrine-consistency` | 0, 0 | 0, 0 | 51 rules and no banned-font conflict with the accepted baseline. |
| `node --test tools/slop-detector/test/` | 0 | 0 | Original unlocked run had 118 passes and one skip. With a scratch, exact-lock Playwright 1.60.0 project, all 119 passed on both revisions, including browser fixtures. |
| `node tools/slop-detector/cli.mjs --tier deep` on clean HTML and seeded token-drift fixtures | 0, 2 | 0, 2 | Clean fixture has no findings and has unassessed token-derived checks. Seeded fixture is correctly blocked. |
| `node hooks/test-banned-font-gate.js`, `test-rendered-font-names.js`, `test-token-file-gate.js` | 0, 0, 0 | 0, 0, 0 | 131/131, 73/73 and 10/10. |
| `node hooks/test-destructive-bash-gate.js` | 1 initial, 0 and 1 on reruns | 1 on observed runs | The unchanged hook intermittently reports unverified Git configuration on ordinary-push fixtures. Baseline passed 61/61 once. In a paired serial rerun baseline had 57/61 and narrowed candidate 58/61, with different failed cases. Test and hook source are identical. This host result remains an open reliability finding. The fixtures inspect commands without executing a push. |
| `node hooks/test-plugin-hook-config.js`, `test-slop-immediate.js`, `test-slop-deep-pass.js` | 0, 0, 0 | 0, 0, 0 | 7/7, 12/12 and 10/10. |
| `node --test tests/file-count.test.js` | 0 | 0 | Four passed. |
| `python -X utf8 tests/agent-integration/test_design_agent_contract.py` and PowerShell counterpart | 0, 0 | 0, 0 | Local agent contract. |
| `python -X utf8 .codex/ensure_model_policy.py --runtime codex --check` | 1 | 1 | Persisted root model-policy drift. Existing pin preserved under cycle scope. |
| Portfolio `scripts/check_token_budget.py . --strict` | 0 | 0 | 0 findings. Baseline AGENTS 18,256 bytes and CLAUDE 212 bytes. |
| `python -X utf8 verify_pack.py` and `verify_mutation_fixture.py` in the P18 synthetic example | 0, 0 | 0, 0 | Standard and mutated retained artefacts passed formula, PDF and round-trip checks. |
| `git diff --check` | 0 | 0 | Whitespace check. |

## Trial verification

The cycle lead maintains the individual renders, measurement record and reviewer packets under `trials/`. The baseline, broad and narrowed U1, U2 and U7 browser-tier slop scans all exited 0 with no findings or unassessed rules at detector-default 390 × 844 and 1440 × 900. Case-specific viewport checks use the trial’s own stated target sizes. The named human verdicts and any unavailable measurement remain `NOT_ASSESSED`.

| Case | Original | Broad | Narrowed | Observed result |
|---|---:|---:|---:|---|
| U1 | 11 | 12 | 11 | Above-fold decision fit improved. In the narrowed replay, the observable next test fell a point. |
| U2 | 13 | 13 | 13 | The release scope remained bounded. Evidence for effective operability was partial. |
| U7 | 12 | 13 | 13 | Blocked-state feedback and recovery gained a point in both candidate runs. Keyboard and assistive-technology evidence remained partial. |
| A1 | 14 | `NOT_ASSESSED` | 13 | The original broad screenshot was captured 290 px below the page top after the keyboard probe. Its original viewport grade is excluded. Directional light in the narrowed viewport remained less clear than the original. |
| A3 | 13 | 13 | 12 | Individual lesson-tile output remained unverified. Light lost one point in the narrowed replay. |
| A4 | 13 | 13 | 13 | Broad lighting improved while focus declined. The narrowed result matches the original rubric profile. |
| A5 | 12 | 12 | 12 | The broad result visibly shows all five 48 px spots. The matched-reference probe still fell from 11 to 9. The brief did not require the centre-square crop probed by the general rubric. |
| A6 | 11 | 13 | 10 | The broad and matched-reference result was 13. The narrowed render preserved value separation, but the hand, tool and rim merged. Its more specific alt text claimed a contact the proof did not show clearly. |

Figures are individual 14-point rubric totals. The same model judged the rendered items independently in each phase. The trial supplies observations about those outputs and allows only a single authored response per case and phase. The broad and narrowed art guidance was rolled back. The restored-source rerun and corrected broad A1 evidence are in the cycle trial packet.

Independent model diff review raised three initial points. Narrowing the blocked-choice requirement to the research question and removing the overbroad painted-game instruction addressed two. The clean and deliberate-negative portability runs addressed the obsolete exception concern. Independent model review of the narrowed four product hunks listed no blockers. It assessed the diff as provided. The validator runs and rendered trials supply separate evidence, and human design approval remains `NOT_ASSESSED`.

## Final committed-source check

The clean clone at `0f8e1a3` passed the engine and portability gates with exit 0. It also passed lexical routing, route existence, the delivery-evidence fixture, catalogue, canonical/house token checks and the package/file/manifest checks with exit 0. It counted 1,466 checkout entries and 1,370 package entries against the 5,000 limit. The full Python suite passed all 201 tests, and the locked Playwright detector suite passed all 119, both with exit 0. The deliberate portability probe against the same revision still returned exit 1 at the synthetic path. The untouched seed fragment remains exit 1 under both profiles. The restored art routes match `6ed0255`. System installation and an end-to-end rebuilt P18 toolchain remain `NOT_ASSESSED`. The P18 verifier evidence above covers its retained artefacts.
