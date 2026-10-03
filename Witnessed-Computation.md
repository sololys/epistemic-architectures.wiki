# 📜 Witnessed Computation

In Epistemic Architectures, execution without verifiable history is structurally invalid. **Witnessed Computation** ensures that every state transition, evaluation attempt, and gate decision is permanently and sequentially bound into an immutable cryptographic witness chain.

---

## 1. The Witness Principle

$$\boxed{\mathbf{\text{WITNESS}} \neq \mathbf{\text{AUTHORITY}}}$$

A common architectural vulnerability is conflating attestation with permission. Recording that an action occurred, or logging that a model had high confidence, does not constitute authority to act.

* **Authority ($\Omega$):** The real-time supervisory decision to permit or deny a transition before consequence occurs.
* **Witness ($W$):** The retrospective, deterministic evidence ledger that documents what occurred, under what parameters, and against which invariant checks.

A witness ledger cannot retroactively legalize an invalid transition; its purpose is forensic transparency and mathematical auditability.

---

## 2. Append-Only Hash Chains

Witness records in software are implemented as append-only cryptographic hash chains:

```text
  ┌────────────────┐       ┌────────────────┐       ┌────────────────┐
  │  Record k - 1  │       │   Record k     │       │  Record k + 1  │
  ├────────────────┤       ├────────────────┤       ├────────────────┤
  │ Event Payload  │       │ Event Payload  │       │ Event Payload  │
  │ PrevHash: Hₖ₋₂ │       │ PrevHash: Hₖ₋₁ │       │ PrevHash: Hₖ   │
  │ Hash: Hₖ₋₁     ├──────►│ Hash: Hₖ       ├──────►│ Hash: Hₖ₊₁     │
  └────────────────┘       └────────────────┘       └────────────────┘
```

The state of the witness ledger $W$ at step $k$ is given by:
$$H_k = \text{SHA-256}\left( H_{k-1} \,\|\, \text{Timestamp}_k \,\|\, \text{State}_k \,\|\, \text{GateDecision}_k \,\|\, \text{EvidenceID}_k \right)$$

### Non-Negotiable Contract on Storage Media
> **Ledger Integrity Boundary:**  
> Software ledgers are append-only cryptographic hash chains, not physical Write-Once-Read-Many (WORM) hardware media. Unless backed by a separately verified, physically non-rewritable optical or hardware controller, software ledgers must be described accurately as cryptographic hash chains.

---

## 3. The Non-Erasure Invariant

When an adversarial attack, invariant violation, or runtime failure occurs, a common software antipattern is to reset or wipe the local session state to restore normal operation.

In Witnessed Computation, **erasure is strictly prohibited:**
1. A system reset appends a `RESET_WITNESSED` event to the hash chain.
2. Prior failed candidates, violation traces, and `KILL` latch events remain permanently recorded in the ledger.
3. Any attempt to rewrite history or truncate previous blocks invalidates the root digest and halts the system.

---

## 4. Forensic Reconstruction and Third-Party Attestation

Because the witness chain is deterministic and zero-dependency, external auditors can verify the system's operational integrity without executing proprietary models or accessing sensitive training weights:

$$\text{Verify}(W) = \bigwedge_{i=1}^n \left( H_i \stackrel{?}{=} \text{SHA-256}(H_{i-1} \,\|\, \text{Payload}_i) \right)$$

If every link holds, the third party verifies that the system operated within its certified epistemic bounds without having to trust intermediate runtime assertions.
