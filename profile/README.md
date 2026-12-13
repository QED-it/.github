# QEDIT

We’re an applied cryptography team focused on **post-quantum (PQ) protocol design**, **formal verification**, and **cryptographic audits**. We work with engineers to define security guarantees, build protocols, and check whether the code delivers those guarantees.

## Post-quantum protocol design

What needs to stay confidential for decades? Which signatures will still need to be trusted? We start with those questions to identify where a protocol relies on assumptions that a quantum computer could break.

We then evaluate how post-quantum primitives fit the system, weighing key and signature sizes, verification costs, and compatibility with existing deployments.

[Explore our protocol design process](https://qed-it.com/services/protocol-design/)

## Formal verification

We use Lean 4 to write machine-checked proofs of specific security properties. For a confidential transfer, for example, we can state precisely what it means to conserve value and prove that every transfer accepted by the model preserves that invariant.

<a href="https://github.com/QED-it/keal"><img src="https://raw.githubusercontent.com/QED-it/keal/main/.github/assets/keal-mark.svg" alt="Keal logo" width="24" align="middle"></a> Our experimental tool [Keal](https://github.com/QED-it/keal) generates Lean 4 models from Rust crates so developers can prove properties of their code and recheck those proofs on every push.

[See how we approach formal verification](https://qed-it.com/services/formal-verification/)

## Cryptographic audits

We review protocol specifications, zero-knowledge circuits, and implementations. We look for gaps between what a protocol promises and what its verifier actually checks. A missing constraint, for example, can let a prover satisfy a circuit with an invalid input.

[Explore our cryptographic audits](https://qed-it.com/services/audits/)

## Explore our work

- [Zcash Shielded Assets](https://qed-it.com/zsa-hub/) — Explore the OrchardZSA protocol we designed to let users issue and transfer assets privately on Zcash.
- [zkInterface](https://github.com/QED-it/zkinterface) — See how a common format lets a circuit written in one framework work with another proof system.

[Get in touch with QEDIT](https://qed-it.com/contact-us/) to discuss a protocol, proof, or audit.
