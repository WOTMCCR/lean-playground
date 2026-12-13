# External Lean results for the cuboid problem list

This note points to an independent proof archive. It does not change the Lean
toolchain or add a library dependency. CCR (WOTMCCR) commissioned this research;
Astra 6.3 Persistent performed the mathematical search and formalization.
The archive records prior work and the limits of each result. It is not a
claim of first discovery or human peer review.

| Scope | External result and checking entry point |
| --- | --- |
| Conjecture E (item 7) | Excludes a prime-power edge in every Euler brick, without assuming primitivity or an integral body diagonal. Also excludes two times a prime power. See [ConjectureE / Sharp, Lean 4.36](https://github.com/WOTMCCR/lean-math-research/tree/0b07596cd6da3ad79b5ed687a81b4b71ca62fd68/snapshot/sources/EulerBrick-Conjecture-E-Lean436). The direct replay uses this repository's original `exists_isEulerBrick_prime_pow_iff` at `fa9f1ab`. |
| Eisenstein family (item 13) | Proves infinite order of the specified family point for the indicated origins on the two-face genus-one curve. This does not construct a perfect A₃ box. See [Eisenstein / Original](https://github.com/WOTMCCR/lean-math-research/tree/0b07596cd6da3ad79b5ed687a81b4b71ca62fd68/snapshot/sources/Eisenstein-Order-Lean433). |
| Polynomial cuboids (two-root question in item 15) | For characteristic other than two, the geometry of a nondegenerate nonproportional cuboid forces at least four projective roots for each edge and the body diagonal after homogenizing to the common degree. This is a restriction on geometric roots, not on the number visible in the base field. See [Answers](https://github.com/WOTMCCR/lean-math-research/tree/0b07596cd6da3ad79b5ed687a81b4b71ca62fd68/snapshot/sources/TwoRoot-Fresh-Lean433). Other questions in item 15 remain outside its scope. |
| Integer perfect cuboids | For a normalized edge N of a primitive perfect cuboid (halve an even edge), a dividing prime power q obeys q^10 ≤ 32 N^6. Additional factor restrictions are documented in the proof archive. See [Cuboid edge bounds](https://github.com/WOTMCCR/lean-math-research/tree/0b07596cd6da3ad79b5ed687a81b4b71ca62fd68/snapshot/sources/Cuboid-ThreeFifths-14396-Lean433). This is a necessary condition, not a resolution of existence. |

The linked proof packages give the exact declarations, pinned dependency
revisions, verification commands, and axiom reports. The external toolchains
are separate from the toolchain of this repository. No Lean source changes
are proposed by this documentation note.
