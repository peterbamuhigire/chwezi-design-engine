# Changes and decisions

The shared trial baseline was frozen in `a09060a` before the active skill edits. Structural validation compares to the original skill revision `6ed0255`.

| Experiment | Candidate change | Intended trial evidence | Recovery |
|---|---|---|---|
| UX-1 | `c57a38a`, scoped in `d4f8fc3`. Existing prototype workflow calls for observable blocked choices relevant to the learning question, recovery and reset, effective hit area, keyboard focus and perceivable feedback. Keep the owner and checkpoint close to the recommendation when the decision artefact holds a build. | First candidate U7 gained on wrong-choice state and recovery. U1 improved on initial decision area. U2 held its score, with operability remaining unassessed beyond partial checks. | Retain the focused prototype guidance. Independent review identified the unqualified blocked-choice instruction. The final wording ties it to the question. |
| ART-1 and ART-2 | `c91146b` tested a general illustration production and critique sequence. `d4f8fc3` reduced it to supplied scenes whose action merges at small size and restored the game route. `e8c6454` restores the remaining original illustration guidance. | A6's matched-reference result rose from 11/14 to 13/14, while A5 fell from 11/14 to 9/14. The narrower A6 result fell to 10/14, with the working hand, tool and rim still merging. A3 showed no placement-proof gain. | Restore the original source and preserve all trial evidence. Future work should retest the specific image action with review at its smallest intended placement. |
| OPS-1 | `d2a1b39`. Removed the single exception whose machine-specific path had already been removed. | Standalone portability and the clean-checkout release gate pass. A disposable document containing a machine-specific checkout path still fails. | Restore the exact entry only if the stated baseline premise was mistaken. |

The retained scope is the prototype workflow and the obsolete portability exception. The final source adds no skill directory and introduces no claim about a current platform or image model. The product, child-standard and font gates retain their authority.
