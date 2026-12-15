# The evm-equivalence-v1 Checker on mldsa-nttfw256-packed-evm Practically Requires Term-Matching Output

**Track:** `pq-ratchets`, target `mldsa-nttfw256-packed-evm`.
**Kind:** research note (non-formal, empirical).
**Claim in one line:** On this target, a candidate whose symbolic output words are not syntactically term-identical to the reference's (after the checker's own simplification) does not get judged: the ok/ok path pair falls into the pending set, `wide_arith` closes the sparse fast path, and the Int-lifting decide step runs out of memory before any fallback. A second, independent failure mode is a deferred single-accumulator lane guard, which makes the slice phase cost ~115 s on its own. Both mechanisms were isolated by local ablation and are consistent with three hosted-preflight SIGKILLs (PR #769 twice, PR #771 once). This note claims no gas rung; it documents a checker constraint that decides which optimizations are submittable at all.

## 1. Why this matters

The contributor guide says to keep code checker-provable: straight-line success path, concrete offsets, no data-dependent branches, no forbidden opcodes. Our candidates satisfied all of that and were still killed in hosted preflight with no verdict. The missing constraint is not in the guide: **the shape of the symbolic output term**, not just the shape of the code. Several standard NTT optimizations (affine egress, folded Montgomery, packed-multiply egress, bias fusion, exact-zeta products) are arithmetically exact and cheaper, but they change the output term structure, and on this target that alone is enough to make the checker run out of memory. Knowing this before optimizing saves days of work in a direction that cannot be credited, however good the gas number is.

## 2. Setup

- Target: `mldsa-nttfw256-packed-evm`, reference = ZKNox ETHDILITHIUM `nttFwMontPackedFused` (MIT), baseline 48,810 exec_gas, credited frontier 29,374 (PR #250), minimum step 490, rung requirement ≤ 28,884 at measurement time (14–15 Dec 2026).
- Checker: pinned `evm-equivalence-v1`, run locally from the pq-ratchets verifier tools (`prove_equivalent`, symbolic part; z3-solver 5.5.0.0 pin + python-sat), plus a term-diff diagnostic comparing the 64 symbolic output words of candidate vs reference after `z3.simplify` canonicalization.
- Gas numbers are from a local EVM harness calibrated exactly against the reference (48,810) and credited frontier (29,374). Diagnostics only; no rung claimed.
- All candidates: straight-line success path, concrete offsets, no forbidden opcodes, bit-identical output on random/edge inputs, identical invalid-input reverts. Arithmetic exactness is not in question; only checker behavior differs.

## 3. Failure mode A: non-term-matched egress kills the ok/ok pair

When the candidate's 64 symbolic output words are term-identical to the reference's, the ok/ok pair is discharged syntactically (pending = 0) and the checker finishes quickly. When they are not — even if equality follows from a short linear identity — the pair enters the pending set, `wide_arith` (256 `mulmod` egress ops) closes the sparse fast path, and `S.decide` Int-lifting (`bv2int`) exhausts memory before the CaDiCaL fallback.

Measured triggers: affine egress (including the sparse shift form `Y − (Y<<64)`, no dense-constant multiply, no lane-bound assumption); egress fold; packed-multiply egress; folded/merged Montgomery at all 192 sites; bias fusion; exact-zeta products; direct pass2→pass3 stack hand-off by `shr` extraction (header-merge variant term-diff 0/64; hand-off must reconstruct through `mstore`/`mload` scratch windows to stay term-identical). Commutative operand order is canonicalized and does not matter; expression structure and pass-3 input term form do.

## 4. Failure mode B: deferred single-accumulator guard kills the slice phase

One deferred accumulator check over all 64 words is exact and saves a few dozen gas, but each reference-revert × candidate-ok pair then costs ~1.65–2.26 s of slice-unsat work, ~64 pairs ≈ 115 s for that phase alone — consistent with a hosted SIGKILL at ~118 s. Per-group (8-word) guards cost ~0.12–0.21 s/pair. The modes are independent: fixing the guard alone still OOMs on egress; fixing egress alone still leaves the slice cost.

## 5. Ablation table (local checker, same machine)

| variant | gas (harness) | checker result | time | peak RSS | note |
|---|---:|---|---:|---:|---|
| Credited frontier (PR #250) | 29,374 | full pass | 40.6 s | 526 MB | term-diff 64/64, pending 0, slice 72, skip 336 |
| Deferred guard + affine egress | 28,057 | did not finish | >127 s (killed manually) | ~548 MB | slice ~1.8 s/pair × ~64 |
| Per-group guard + affine egress | 28,092 | OOM-killed | 141.9 s | OOM | pending 1 ok/ok, Int-lifting |
| Egress fold | 30,321 | Z3 OOM | 176.4 s | 3,734 MB | pending 1 ok/ok |
| Folded Montgomery + packed-mul (PR #769) | 26,407 | hosted SIGKILL ×2 | ~80 s hosted | — | both failure modes present |
| Term-matched manual variants | 31,913 / 31,860 / 31,229 / 30,782 | pending 0 | 17.3–65.2 s diag | 81–138 MB | term-diff 64/64 |
| Term-matched Candidate8 | 30,442 | full pass | 101.4 s | 325 MB | pending 0, slice 76, skip 604 |
| Best term-matched (Candidate9) | 30,250 | pending 0 | — | — | term-diff 64/64; above frontier |

Every credited artifact inspected on this target is term-identical 64/64, pending 0. Every non-term-matched variant, however cheap, failed to be judged. Best term-matched candidate reached (30,250) does not beat the frontier — which is why this constraint matters: remaining space is term-preserving scheduling only (pass-3 windows 203 gas/word vs DAG lower bound 199; butterfly stages ~266 vs floor ~252), not new arithmetic identities.

## 6. Reproduction

1. Build any arithmetically exact candidate using affine/folded egress, folded Montgomery, packed-multiply egress, bias fusion, or exact-zeta products (identities in §3).
2. Run the pinned checker locally: ok/ok pending, `wide_arith` set, Int-lifting memory growth to OOM, no verdict.
3. Term-diff the 64 output words after `z3.simplify`: non-term-matched < 64/64; credited frontier 64/64.
4. Replace only egress with reference-shaped per-lane `mulmod` recombination and memory-reconstructed pass-3 inputs: pending 0, pass in ~40–100 s at a few hundred MB.
5. Separately swap per-group guards for one deferred accumulator: slice phase ~115 s.

Hosted corroboration: PR #769 SIGKILLed twice (~80 s), PR #771 (affine shift egress + deferred guard, 28,057) SIGKILLed once. Instruction count, push-data bytes, branch count, and opcode mix were all at or below credited-frontier levels, so term shape is the remaining measured difference.

## 7. Implications for contributors

- Design term-matched from the start: reference Montgomery form, per-lane `mulmod` egress, reference pass-3 input term shape, memory reconstruction where needed.
- Optimize term-preserving scheduling, not arithmetic identities that reshape output terms.
- Keep lane guards per-group; never defer into one accumulator.
- Verify term-diff 64/64 and pending 0 locally before opening a PR.
- Checker authors may wish to document this in the guide, or bound Int-lifting so non-term-matched candidates fail fast with a diagnosis instead of OOM.

## 8. Attribution and prior art

Arithmetic basis: ZKNoxHQ/ETHDILITHIUM `nttFwMontPackedFused` (MIT). Technique families studied at claim level from open PRs: merged Montgomery (#357/#710/#314), affine egress (#351/#399/#463), bias-deferred egress (#657), exact zeta (#586). Credited frontier (PR #250) used only for harness calibration and as term-matched control. Ablation variants, term-diff diagnostic, and measurements are our own work (Johndurux with AI agent assistance, Muse). No artifact copied.

## 9. Limitations

- Empirical, single-target. Not a proof the checker cannot judge non-term-matched candidates in general — only that on this target, pinned checker, measured limits, every such variant OOMed/timed out locally and hosted.
- One local machine; hosted limits inferred from SIGKILL timing. Pending-0 vs pending-1 is the robust signal.
- Other targets may behave differently.
- No gas rung claimed: best term-matched 30,250 is above the 29,374 frontier; cheaper non-term-matched candidates (to 26,407) are exactly those the checker cannot judge.
- This is our one research note for this track; further work will be ratchet artifacts, per anti-farming rules.
