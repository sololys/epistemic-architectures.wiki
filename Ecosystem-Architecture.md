# 🌐 Ecosystem Architecture

The Sololys research ecosystem enforces an uncompromising separation between theory, exploratory notes, public software demonstrations, and physical domain applications. This ensures that no single repository can conflate speculative inquiry with verified operational truth.

---

## 1. The Four-Pillar Ecosystem Topology

```text
                               ┌────────────────────────────────────────────────────────┐
                               │                    PUNKT // THEORY                     │
                               │             sololys/epistemic-architectures            │
                               │  • Conservative theory anchor & formal definitions     │
                               │  • Zenodo Persistent Working Paper (10.5281/zenodo.18436983)│
                               │  • Descriptive / non-operational / CC BY-ND 4.0        │
                               └───────────────────────────┬────────────────────────────┘
                                                           │
               ┌───────────────────────────────────────────┼───────────────────────────────────────────┐
               ▼                                           ▼                                           ▼
┌───────────────────────────────┐           ┌───────────────────────────────┐           ┌───────────────────────────────┐
│         BANE // NOISE         │           │     Ω // CONSEQUENCE POP      │           │      BIO-INORGANIC SEED       │
│  epistemic-architectures-notes│           │  ky-rox-public-demonstrators  │           │ femos-biomimetic-nitrogenase  │
│  • Exploratory path-field     │           │  • Deterministic demonstrators│           │  • Electrocatalysis: N₂ → NH₃ │
│  • Working notes & sketches   │           │  • Brahman.1 verification     │           │  • FeMoco cluster validation  │
│  • Non-canonical by design    │           │  • Zero-dependency audit sink │           │  • QSA 5V hardware actuation  │
└───────────────────────────────┘           └───────────────────────────────┘           └───────────────────────────────┘
```

---

## 2. Epistemic Separation of Concerns

To preserve technical and legal integrity, the ecosystem enforces four fundamental distinctions:

```text
THEORY       != DEMONSTRATOR
WORKING NOTE != CANON
OPEN         != COMMITTED
WITNESS      != AUTHORITY
```

1. **`epistemic-architectures` (`PUNKT // THEORY`):**  
   The conservative reference anchor. Contains immutable definitions, architectural framing, and citations. Holds no operational software or physical execution authority.

2. **`epistemic-architectures-notes` (`BANE // NOISE`):**  
   The exploratory workspace. Contains reviewed notes, conceptual drafts, and boundary sketches. Everything here operates under the status contract: `CANONICAL=false`, `COMPLETE=false`, `CHANGE_EXPECTED=true`.

3. **`ky-rox-public-demonstrators` (`Ω // CONSEQUENCE POP`):**  
   The frozen attestation sink. Contains sanitized, zero-dependency Python demonstrators illustrating fail-closed state machines and divergence checks. Governed by a strict 25-file allowlist.

4. **`femos-biomimetic-nitrogenase` (`BIO-INORGANIC SEED`):**  
   The physical realization domain. Focuses on the catalytic reduction of atmospheric nitrogen via synthetic iron-molybdenum-sulfur clusters. Governed by quantum state actuation (QSA) and strict isotopic/thermodynamic admissibility gates.

---

## 3. Public Boundary Enforcement

Every repository in the ecosystem maintains an automated, fail-closed public surface gate:
* **Allowlist Enforced:** Files must be explicitly registered in `.github/public-paths.txt`. Any unlisted file causes CI to fail immediately.
* **Size Bounded:** File sizes are restricted (e.g., `< 512 KB` per tracked item) to prevent accidental data leakage.
* **Sanitized Surface:** Internal solver geometry, private keys, operational thresholds, and proprietary lab logs are strictly prohibited from public branches.
