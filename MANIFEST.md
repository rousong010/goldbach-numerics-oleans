# ResearchSupport.Numerics trusted-input olean bundle

Built 2026-12-19 against the project environment: Lean 4.36.0 (leanprover/lean4:v4.36.0, commit 611c117), Mathlib fc4f59e577feb1a4956671bc04ac18aaaf8cd842.
Sources: goldbach-proofs PR #8253 branch `attack/trusted-numerics-psi-v2` head 02aeabcce67d (fork rousong010/goldbach-proofs).

## Contents (module -> olean sha256 / source sha256)
- `ResearchSupport.Numerics.ApPsiBmor`: olean sha256 `0529fb48a49ced19500046d2715b3912231e0d47b6dbb31203ace71ef477c2a7` (34440 bytes), source sha256 `ac92603370cf67bd97a9858876b6565384fe895c707ee90295bd1b8ecda0c2e3`
- `ResearchSupport.Numerics.ApPsiBmorSqrt`: olean sha256 `736c3e6bd9de7c177db30d8b16cec41861252edc57e71b4a6bd0294c6b05abae` (16280 bytes), source sha256 `ba4c8ada4e2f4f1fe9ec62cddf817e8d1d30574ea836ec887d875dbb3ab8f746`
- `ResearchSupport.Numerics.BklnwTable8`: olean sha256 `373aba0154fb7835238b568340b4b4d603203eca9b96c3313341a4835a78c239` (960096 bytes), source sha256 `f0da7c36f5c7cf09fee8bf50a60ebc16f16199a126a76929a652a841b16b3b9d`
- `ResearchSupport.Numerics.BmorPerQ`: olean sha256 `4182cc176e626e5a5ad6c3f4b0895d962c87557601510042370a9ae30d1b94db` (883144 bytes), source sha256 `87eecf0ce93466ecdfe6891a7e9ac96b63019491c4c4b1438689de482949fdd8`
- `ResearchSupport.Numerics.ButheTable1`: olean sha256 `efe4b1c1dfa7565c5f398fd64949765fccbd2b30bc298ed77b2ee1e98cdb2785` (1209712 bytes), source sha256 `1b34d546380b2bb95c20e503e399d0ca7ca47131b234bc15edbfbb314f0fd63c`
- `ResearchSupport.Numerics.PsiBethe`: olean sha256 `add58af7633bdf9264ee12e848fab77830a8f1996caeb6bb346673ca3a290fda` (28456 bytes), source sha256 `3746ef04a1cbccf577a87bf244b2c1c88bf479806c10d9a7a86e56ec589aa3e6`

## Trusted inputs (named axioms) these modules carry
- `ResearchSupport.Numerics.table1_bounds` (Buthe Table 1 rows, x in [1e10, 1e19])
- `ResearchSupport.Numerics.bmobr_thm1_1_blanket` (BMOR Thm 1.1, 1/840 x/log x)
- `ResearchSupport.Numerics.bklnw_table8_bounds` (BKLNW Table 8)
- `ResearchSupport.Numerics.bmobr_thm1_9_blanket` (BMOR Thm 1.9, 1.745 sqrt x)
- `ResearchSupport.Numerics.psi_error_bound_094_small` (Buthe small range 11 < x <= 1e10)
- `ResearchSupport.Numerics.bmor_psi_per_q_small` (BMOR per-modulus Thm 1.1)

Each source module is also provided; the files are the exact sources from PR #8253 head.
