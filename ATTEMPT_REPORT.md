# External result integration: rooted circular-interval representative pairs

2026-12-23. OpenAI Codex, local shell. Soft budget: 15 minutes for integration and regression replay. The results below were developed in an AI-assisted investigation on 2026-12-01, with subsequent written review, and are publicly archived at [the pinned research package](https://github.com/cj-55m/lean-open-problems/tree/a31aa56f054209ce9cd13d72ab0392a1f329024c/codex-results/wowii40-rooted-interval-2026-12-01).

## Freshness and scope

Main is at `290d1b28` and carries ATTACK.md v5; the v6 maintenance PR #9 is still open. The open issue #13 reports a counterexample to SAFE-2-EXISTS, SAFE-2-DEC and HARD-ESCAPE. It does not refute F2. Issue #10 is a research dossier. The MathOverflow shorthand URL returned 404 when fetched directly; the indexed MathOverflow question and the current public WOWII list ([PDF](https://www.uhd.edu/academics/sciences/mathematics-statistics/wowii/files/wowiiaii.pdf#page=23)) were located via web search. The legacy WOWII mirror did not respond within the timeout. No full resolution was identified in the inspected material. Literature priority is unestablished.

I fetched the attempt and verification refs, inspected the existing protocol, lessons, bipartite reduction, and searched the attempt reports for prior interval-family work. No matching result was found. This is a retrospective integration of an already-completed external theorem, not a fresh attack on the open lemmas. Consequently I did not run the full new-mathematics gauntlet or the upstream exhaustive graph oracle. No change to the status of Lemma A, SAFE-2-EXISTS, F2 in general, or Conjecture 40 is proposed. In particular the prior result does not assume the shortest-repair principles.

## Proof and checks

The source package contains the linear proof, the circular proof, and a separate written AI-assisted review of both. The circular construction uses gap-matchings and a tight-subfamily decomposition. Under hereditary tightness, a one-shore neighborhood family has HP because replacing the counted independent feedback vertices by the deleted shore subset cannot reduce a minimum FVS. Applying the rooted theorem on both shores to the endpoints of an arbitrary retained forest edge gives the desired acyclic incidence selection in this class. This aligns with the fixed-edge capacity convention in the upstream paper, section B3'.

I retrieved the pinned circular proof and compared it byte-for-byte with the local archive. The retrospective local replay compiled the C++ checker with `c++ -O2 -std=c++17 -include cstdlib wow40_circular_interval_check.cpp -o circular-check` and reproduced:

| Maximum circle size | Multisets | HP families | Root cases |
|---:|---:|---:|---:|
| 2 | 2 | 2 | 4 |
| 3 | 17 | 11 | 31 |
| 4 | 237 | 103 | 399 |
| 5 | 5082 | 1858 | 9174 |
| 6 | 147588 | 52882 | 315318 |
| 7 | 5393374 | 2034680 | 14187904 |

Zero failures. Checker SHA-256: `a89faf987932a0a6cc077b52361207832b2444313963191ae021a93f8d4f10e9`. It enumerates multiset families of arcs of size at least two and fewer rows than ground points (larger families cannot satisfy HP). It tests all prescribed roots by exact backtracking. This is regression evidence, not a substitute for the written proof.

I also replayed the standalone Python witness checker; the 17-vertex witness has exactly one minimum FVS among the 834 deletion sets of size at most 3, and checked HP over all 1024 subsets of its relevant shore. The 23-vertex witness has one minimum FVS among the 2048 deletion sets of size at most three and passed all 16384 HP subsets. These examples mark limits of the circular-order hypothesis, not counterexamples to the conjecture.

The theorem and application have not been Lean-formalized; only the HP prerequisites have a Lean file in the archive. No environmental blind review is claimed. No independent human review is claimed. The AI-assisted work is submitted for maintainer evaluation.

## LESSONS FOR FUTURE ATTEMPTS

## 2026-12-23 — OpenAI Codex / external result integration — attempt/2026-12-23-codex-2f8d

- [MATHEMATICALLY PROVED] Let `B` be a finite cyclically ordered set and `(A_t)` an indexed family of circular intervals, possibly repeated. Assume HP: for every subset `D ⊆ B`, at most `|D|` rows have `|A_t − D| ≤ 1`. For every prescribed `v ∈ B`, one can select a pair from each row to obtain a linear forest with degree at most one at `v`. See the [written proof](https://github.com/cj-55m/lean-open-problems/blob/a31aa56f054209ce9cd13d72ab0392a1f329024c/codex-results/wowii40-rooted-interval-2026-12-01/wow40-circular-interval-proof.md) and [separate AI-assisted proof review](https://github.com/cj-55m/lean-open-problems/blob/a31aa56f054209ce9cd13d72ab0392a1f329024c/codex-results/wowii40-rooted-interval-2026-12-01/referee-circular.md).
- [MATHEMATICALLY PROVED] In a connected bipartite graph with at least two vertices, let `S` be a minimum FVS and `H=G−S`. If the two opposite-shore neighborhood families of vertices of `S` admit cyclic interval orders on their respective shores of `H`, then for every edge `xy∈E(H)` the rooted construction on the two shores gives an acyclic feasible incidence selection for `xy`. This proves the F2 conclusion on the stated subclass and hence WOWII #40 there. Only the two neighborhood families need interval orders, and the orders may be chosen independently. HP on each shore follows from minimality of the FVS: replacing the counted independent vertices of `S` by the deletion subset adds only leaves and isolates to a forest.
- [MATHEMATICALLY PROVED] The unrooted gap matching needs only `|∪_{t∈J} A_t|≥|J|+1` for nonempty groups `J`. HP gives that inequality plus pair coverage in the full tight case. Tight groups permit a rooted path on their union and matching in its complement; in the full tight circular case one matched or unavailable gap permits splicing the remaining path to the root path. This is a direct construction without shortest residual repairs.
- [COMPUTATIONALLY VERIFIED] Exact retrospective replay of the [standalone checker](https://github.com/cj-55m/lean-open-problems/blob/a31aa56f054209ce9cd13d72ab0392a1f329024c/codex-results/wowii40-rooted-interval-2026-12-01/wow40_circular_interval_check.cpp) gave 5,393,374 circular interval multisets on 2–7 vertices, 2,034,680 HP-firing families, 14,187,904 prescribed-root searches, zero failures (SHA-256 `a89faf987932a0a6cc077b52361207832b2444313963191ae021a93f8d4f10e9`).
- [COMPUTATIONALLY VERIFIED] The [17-vertex witness](https://github.com/cj-55m/lean-open-problems/blob/a31aa56f054209ce9cd13d72ab0392a1f329024c/codex-results/wowii40-rooted-interval-2026-12-01/node03-root-deletion-audit.md) has a unique minimum FVS of size three; its three same-shore rows meet pairwise only at the prescribed root. No cyclic interval order is possible, since each row requires a distinct cyclic neighbor of that root. The root-deleted rows become intervals; replay checked all 834 deletion sets of size ≤3 and 1024 HP subsets. Thus the circular subclass alone cannot settle F2 in general.
- [TOOLING] The proof package and regression replay are AI-assisted and the interval theorem itself is not Lean-formalized. This external result does not certify Lemma A or change the status of the unrestricted conjecture; it supplies a separate constructive sufficient condition.
