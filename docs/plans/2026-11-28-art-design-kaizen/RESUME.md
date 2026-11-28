# Resume the art and design Kaizen

Work from `kaizen/2026-11-28-art-design-kaizen` and keep `6ed0255` as the baseline. The Design owner edits the Design repository only. The cycle lead owns the trial and reviewer packet. Read the [execution plan](PLAN.md) and [cycle evidence](../../kaizen/2026-11-28-art-design-kaizen/00-scope-and-evidence.md).

1. Freeze the trial outputs and criteria before editing active skills. Record the baseline commands, exit codes and existing failures.
2. Trace each target miss to its actual route. Change the smallest existing owner that can affect it. Record the target cases, the expected effect, the counter-metrics and the rollback before trying the change.
3. Run the lexical and structural checks and report the exact candidate paths and revision to the cycle lead. Run the fixed trial again with the candidate, preserving independent baseline artefacts.
4. Retain candidates only on observed benefit without an unexplained regression. Revert a failed candidate commit or remove its exact owned edits before rebasing the trial record. Keep unrelated working files intact.
5. Check the final diff, rerun validators, regenerate and verify the plugin manifest using its generator, and record unresolved reviewer and environment gaps. Link the final reviewer packets, record the recheck date and commit locally.

Human usability and art-direction verdicts remain `NOT_ASSESSED` until there is qualified review. No push, release, source-text transfer or policy-pin edit is in scope.
