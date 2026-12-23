> **[Lumina-RI · Nonadiabatic pairing and phase coherence](https://nicholaskouns-create.github.io/bi-a7-semimetal-proofs/research/eliashberg/lumina-ri/)** — Momentum-resolved crossed self-energy and pairing Jacobian, 13 computed records including nonconvergence, conditional BKT stiffness · [research package](research/eliashberg/lumina-ri/README.md) · [PDF](research/eliashberg/lumina-ri/monograph.pdf).

> ⚛️ **[E₄₇ Φ₄ LIVE QUANTUM CIRCUIT](https://nicholaskouns-create.github.io/qsvt-phi4/)** · [250D QSP / 500D LCU full interactive diagram](https://nicholaskouns-create.github.io/E47-Kartekeya/interfaces/qsvt-phi4-circuit/) · [First-principles formalism and 14-check NumPy certificate](https://github.com/nicholaskouns-create/E47-Kartekeya/tree/main/research/e47/qsp_phi4). Cross-repository research link; not an independent validation in this repository.

# bi-a7-semimetal-proofs

> **The paper:** N. S. Kouns, [Moment selection in tensor powers of SU(2) representations: Fibonacci–Lucas carriers and a Pell ladder](https://doi.org/10.5281/zenodo.25579297), preprint, 2026. DOI 10.5281/zenodo.25579297.

> **Current license:** [All Rights Reserved](LICENSE) for owned original material. No new reuse permission, except for the proof files. Earlier licenses and third-party/public-domain rights remain unaffected.
>
> **Proof files are open:** the Lean and Coq proofs here are licensed under [Apache 2.0](LICENSE-PROOFS). Use them, share them and build on them.


> **Current licensing:** [All Rights Reserved](LICENSE) for original material owned by Nicholas Shane Kouns. No new reuse permission is granted, except for the proof files. Previously granted licenses and third-party/public-domain rights remain unaffected.


Python certificates for the bismuth A7 cell and the semiconductor/semimetal edge sign.

- `python/plate2_reconciliation_proof.py` — C1–C4: cell shells, density, melting sign.
- `python/bi_topology_proof.py` — P1 cell shells, P2 T–L overlap block, P3 Berry sign flip.
- `python/semimetal_semiconductor_proof.py` — S1–S6 on the sign of E_g.
- `PROOFS.md` — the statements, with the 15 October 2026 erratum at the top.
- `records/` — run output from the current scripts. The PySCF record is a 2x2x2 ECP mesh, not an L-point SOC band.
- `research/` — executable A7 spin-orbit, layered-interface, LDOS, pairing-boundary, and bulk-calibration simulations added 15 October 2026.

```bash
python python/plate2_reconciliation_proof.py
python python/bi_topology_proof.py
python python/semimetal_semiconductor_proof.py

python research/bismuth_heterostructure/run.py
python research/bismuth_pairing/boundary.py
python research/bismuth_material_calibration/calibrate.py
python research/bismuth_interface_ldos/ldos.py
python research/a7_validation/validate.py
```

Each proof script prints its certificate as JSON and exits nonzero if any statement fails. CI runs the original proof suite on every push and pull request. See `research/README.md` for the evidence boundary and reproduction notes for the newer simulations.

[The E₄₇ spectral kernel · formalism and verification](app/e47-spectral-kernel/README.md)


<!-- FUN-WITH-EINSTEIN-2026 -->
### 🪐 Fun With Einstein · Interactive spectral & quantum lab

[Launch Fun With Einstein](https://nicholaskouns-create.github.io/fun-with-einstein/) · [Source & Python/Lean/Coq proof modules](https://github.com/nicholaskouns-create/E47-Kartekeya/tree/main/docs/fun-with-einstein) · [CI compiler status](https://github.com/nicholaskouns-create/E47-Kartekeya/actions/workflows/fun-with-einstein.yml).

Fivefold C₅ eigenvalue ratio = φ⁻²; 125D Casimir E₄₇ projector; 250D quantum-ancilla probability α=47/(125φ²); stationary Einstein-equation recovery. Spectral simulation and gravitational statements have different evidence classes.
<!-- /FUN-WITH-EINSTEIN-2026 -->


---

### Interactive E₄₇ spectral geometry (computed)

[**Open the standalone E₄₇ 3D visualizer**](./e47-geometry/index.html) · [**Open on GitHub Pages**](https://nicholaskouns-create.github.io/bi-a7-semimetal-proofs/e47-geometry/)

An additive, mobile-friendly research instrument showing the 125-site product-spin lattice, the exact 47-dimensional projector-density field (125 rational samples with denominator 315), five orthogonal axial slices, the seven SU(2) spectral sectors, optimal contraction Γ* = I − K²/99144 and the five-stage exact polynomial projector. The volumetric embedding is a coordinate visualization, not a claim that E₄₇ is a physical three-dimensional solid. No existing instruments are replaced.


<!-- ΩBA-PROOF-LINK-20261124 -->
### ΩBA · First-Principles Triadic Contraction and E₄₇ Continuity

[**Open the light-mode interactive ΩBA proof plate**](https://nicholaskouns-create.github.io/omega-ba/) · [Local Unicode derivation](omega-ba/README.md) · [Executable NumPy validation](omega-ba/omega_ba_validation.py) · [Local interactive page](omega-ba/index.html).

A mathematical three-stage alignment → binding → commitment map (𝒪=A∘B∘Ω), Banach strict-contraction proof with explicit assumptions, and a distinct E₄₇ spectral complement contraction (125→47, rate 15/17). Python tests and evidence boundaries are supplied; acoustic, biological and retrocausal effects are not asserted.
<!-- /ΩBA-PROOF-LINK-20261124 -->

<!-- E47-RELATED-REPOS:BEGIN -->
## Related E47 repositories

**Hub:** [E47-Kartekeya](https://github.com/nicholaskouns-create/E47-Kartekeya) holds the canonical E47 kernel, certificates and tests; start there for authority on definitions. Its [Repository constellation](https://github.com/nicholaskouns-create/E47-Kartekeya#repository-constellation) table is the master index of this family.

- [E47-Kartekeya](https://github.com/nicholaskouns-create/E47-Kartekeya) — Hub: finite E47 kernel, certificates, tests, City runtime, Q5 packing ledger
- [Identity](https://github.com/nicholaskouns-create/Identity) — Research laboratory: Lean 4 / Coq proof certificates, LERI, Mnemosyne
- [nicholaskouns-create.github.io](https://github.com/nicholaskouns-create/nicholaskouns-create.github.io) — Root GitHub Pages site, README router and cross-repository vestibule
- [tower](https://github.com/nicholaskouns-create/tower) — Fibonacci–Lucas tower research environment (in-browser runner and receipts)
- [Time](https://github.com/nicholaskouns-create/Time) — E47 Quantum Clock: phase readout, protected clock memory, networked dynamics
- [Radar](https://github.com/nicholaskouns-create/Radar) — Grid × Radar multimodal live observatory and optical–radar atlas
- [E47-Electroweak-Identities](https://github.com/nicholaskouns-create/E47-Electroweak-Identities) — Frozen E47 electroweak identities and mass-ladder recovery
- [E47-Foundry-Lifetime-Intersection](https://github.com/nicholaskouns-create/E47-Foundry-Lifetime-Intersection) — Foundry Data Lifetime algebra run through the locked E47 kernel
- [auth-kernel](https://github.com/nicholaskouns-create/auth-kernel) — Authorization separation kernel (White Hats)
- [Genesis](https://github.com/nicholaskouns-create/Genesis) — Open EEG intent-decoder benchmark
- [Kiliani](https://github.com/nicholaskouns-create/Kiliani) — Critical dossier of the Passiones of St Kilian and the Killion–Kouns family archive

Root site: [nicholaskouns-create.github.io](https://nicholaskouns-create.github.io/).

Catalogues: [Public App Index](https://gem-sunny-beacon-mountain.grok.me/) · [Instruments](https://nicholaskouns-create.github.io/instruments/) · [E47 Identity bulletin](https://nicholaskouns-create.github.io/e47-identity/).
<!-- E47-RELATED-REPOS:END -->


<!-- E47-QEC-LINK-20261129 -->
### E₄₇ quantum error correction · linked research

[Canonical QEC proof and Python validator](https://nicholaskouns-create.github.io/E47-Kartekeya/interfaces/e47-qec/) · [Repository evidence](https://github.com/nicholaskouns-create/E47-Kartekeya/tree/main/research/e47-qec) · [Identity mirror](https://nicholaskouns-create.github.io/Identity/research/e47-qec/). Exact 47-dimensional spectral sector, an explicitly correctable isometric error family, and deterministic CPTP recovery for that specified channel. Numerical simulation, not hardware evidence; this reference is additive and independent.
<!-- /E47-QEC-LINK-20261129 -->
