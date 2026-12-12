# Challenge 22 primary assumption ledger

This ledger is generated from the isolated **unverified partial L6 experiment**, not the green primary CI commit. It separates the source-bound assumption footprint from any future proof result.

## Seven named imported laws

| ID | Symbol | Declaration line | Calls in primary iterator proof | Role |
|---|---|---:|---:|---|
| L1 | `Searcher_state_cancel` | 13 | 3 | Destructively cancel the opaque module refinement into native ownership. |
| L2 | `Searcher_state_send` | 18 | 9 | Move the opaque refinement between threads only under the native Send fact. |
| L3 | `Searcher_share_refinement` | 32 | 3 | Turn a full borrow of the refined slot into native sharing plus an observation. |
| L4 | `Searcher_shared_mono` | 36 | 1 | Restrict a shared observation to a shorter included lifetime. |
| L5 | `Searcher_shared_sync` | 40 | 1 | Move a shared observation between threads only under the native Sync fact. |
| L6 | `Searcher_shared_init_ref` | 48 | 1 | Original full sharing-and-observation import retained at the ghost `init_ref_SplitInternal` hook. |
| L7 | `require_double_ended_contract` | 169 | 6 | For a live assumed-correct searcher whose type carries DoubleEndedSearcher, expose the non-crossing joint-history fact used by double-ended iterator wrappers. |

These seven declarations are not body proofs. They are the explicit Pattern-module interpretation used by the generic iterator proof. The challenge specification permits assuming the safety and functional correctness of `library/core/src/str/pattern.rs`; the review question is whether these declarations faithfully state that permitted behavior.

## Other imported Pattern contracts

The proof also imports the constructor, getter, directional-match, and exclusive-reference contracts listed in `ASSUMPTION_LEDGER.json`. This **partial experiment adds** `Searcher_observation_rebind` (line 57, one call at the nonghost remainder initializer) after native `init_ref_share_m` has established physical sharing and the initialized-reference borrow. The original L6 still supplies both at the separate ghost hook. “Seven” therefore names only the original six lifecycle laws plus L7, not the total number of imported contracts.

## Explicit `assume_correct` bodies in the positive primary proof

| Function | Location | Basis |
|---|---|---|
| `next_code_point` | `validations.rs:50` | Challenge assumption for `validations.rs` |
| `next_code_point_reverse` | `validations.rs:109` | Challenge assumption for `validations.rs` |
| `utf8_char_width` | `validations.rs:172` | Challenge assumption for `validations.rs` |
| `sum32__VeriFast_wrapper` | `iter.rs:853` | Exact fixed32 Kani bridge replayed by R1 |

## Primary-path exclusion

The callback field-variance verifier extension—including its internal `#assume false`—is **not** in the R1/R2 repository workflow, the generic positive proof command, or the primary claim. It remains optional research evidence in the larger offline R2 archive only.

## Claim boundary

The green base commit recorded an unbounded 16-slot proof under its earlier L6 contract, with 2,404 statements in the main profile and 2,511 with composed clients. For this partial variant, hosted CI on `01027c28` observed `main_on` pass with **2,408** statements before the driver rejected the stale 2,404 pin. The **2,515** composed-client target is a provisional +4 hypothesis, not a result. `main_off`, clients, all semantic controls, and both source refinements must pass before any submission claim.
