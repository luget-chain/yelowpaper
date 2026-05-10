# LUGET Yellowpaper

## A Dual-Domain, Object-Centric, Hybrid Layer-1 Blockchain

### Formal Technical Specification — Version 0.1.0 (Pre-Implementation Draft)

**Author:** Kipngetich Clinton
**Status:** Architecture Complete, Unaudited
**Location:** Waigeri, Bomet County, Kenya

---

## Abstract

This document is the formal technical specification for the LUGET protocol: a dual-domain Layer-1 blockchain consisting of a UTXO-based Core for sound money and an object-centric Virtual Machine for safe programmability, connected by a cryptographically firewalled bridge and secured by a single validator set with partitioned economics. It specifies the state transition functions, consensus mechanism, cryptoeconomic security model, governance architecture, and genesis distribution parameters necessary for a compatible client implementation. The architecture enforces three invariants: no inflation across domains, no unauthorized exit from the VM, and no permanent capital trap in the event of VM failure.

---

## Table of Contents

1. Introduction and Design Philosophy
2. The LUGET Core (Sound Money Layer)
3. The LUGET Virtual Machine (Programmable Layer)
4. The Firewalled Bridge (Inter-Domain Protocol)
5. Consensus Mechanism (Unified Dual-Duty Validator Protocol)
6. Validator Economics and Cryptoeconomic Security
7. Governance Architecture
8. Genesis Distribution and Monetary Policy
9. Networking and Peer-to-Peer Protocol
10. Cryptographic Primitives and Parameters
11. Attack Vectors and Mitigations
12. Upgrade Path and Versioning
13. Formal Definitions and Notation
14. References
15. Appendices

---

## 1. Introduction and Design Philosophy

### 1.1 The Duality Problem

Existing blockchain architectures merge monetary sovereignty and programmability into a single fault domain. This creates an irreconcilable tension: sound money requires minimal attack surface, while rich programmability expands it indefinitely. No deployed blockchain resolves this at the protocol level.

### 1.2 LUGET's Thesis

A single validator set can secure two logically separated execution domains with distinct risk profiles, connected by a cryptographically firewalled bridge, if and only if incentives are partitioned and governance is fractured such that no single institution can compromise the separation.

### 1.3 Design Axioms

1. Monetary sovereignty must never depend on VM correctness.
2. The base asset must enter circulation exclusively through work, not allocation.
3. Governance must require multiple independent institutions to collude for any significant change.
4. The object model must make unsafe operations inexpressible at the type level.

### 1.4 Trust Model and Assumptions

- Honest-majority-of-stake for liveness.
- Honest-minority-of-stake for safety (via slashing).
- No trust in councils or commissions for monetary integrity.
- Assumption of cryptographic hardness of specified primitives.

---

## 2. The LUGET Core (Sound Money Layer)

### 2.1 UTXO Model with Extensions

The Core state is a UTXO set. Standard transaction format follows Bitcoin's model with Schnorr-like signatures. The CLock UTXO is introduced as a first-class protocol object.

### 2.2 CLock UTXO Specification

A CLock (Collateralized Lock) is a UTXO with extended fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| Amount | u64 | Quantity of LGT locked |
| OwnerPubKey | bytes | Core address with unilateral close right |
| UUID | bytes32 | Globally unique identifier |
| StateRootAnchor | bytes32 | Latest VM epoch state root (initially null) |

Creation: Only from standard UTXO spends, with fee paid to Pool A.
Close paths: (1) VM withdrawal proof, (2) Timeout-based unilateral close.
Timelock: 10,000 blocks (approximately 2 days at target block time).
Unilateral close fee: 0.1% of locked amount to Pool A.

### 2.3 Block Structure

Block header fields: PreviousHash, MerkleRoot (UTXOs), BridgeInRoot, BridgeOutRoot, EpochStateRootAnchor, Timestamp, BlockHeight.
Block body: Ordered list of Core transactions.

### 2.4 Core Transaction Types

- StandardTransfer: Input UTXOs → Output UTXOs
- CLockCreate: Standard UTXO → CLock UTXO + Fee
- CLockClose_VMProof: CLock UTXO → Standard UTXO (requires valid bridge withdrawal proof)
- CLockClose_Unilateral: CLock UTXO → Standard UTXO (requires timeout + owner signature + penalty fee)
- ValidatorStake: Standard UTXO → Stake UTXO
- ValidatorUnstake: Stake UTXO → Standard UTXO (requires cooldown expiration)

### 2.5 Fee Specification

All fees denominated in LGT. Standard transfer fee burned. CLock create fee paid to Pool A. Unilateral close fee paid to Pool A.

---

## 3. The LUGET Virtual Machine (Programmable Layer)

### 3.1 Object Model Formal Definition

Every object is a struct with four mandatory fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| ObjectID | bytes32 | Globally unique, deterministic: hash(creator_tx_hash, index) |
| TypeID | bytes32 | Identifier of the object's type |
| Owner | address or ObjectID | Owner address or parent object ID |
| Data | bytes | Arbitrary payload defined by Type |

### 3.2 Ownership Modes

Three exclusive states enforced at runtime:
- Address-Owned: Owner is a user's public key hash.
- Object-Owned: Owner is another object's ObjectID (composition).
- Shared: Owner is a special constant (readable by all, mutable by none).

### 3.3 Type System

Types declare structure, functions, and four ability tags:

| Ability | If Present | If Absent |
| :--- | :--- | :--- |
| Copy | Object can be duplicated | Object is unique |
| Drop | Object can be silently deleted | Must be explicitly consumed |
| Store | Can be placed inside another object | Must remain top-level or ephemeral |
| Key | Has global ID and can be owned | Ephemeral, transaction-scoped |

Monetary types (Coin<LGT>) declare Key + Store. Copy and Drop are explicitly absent. The runtime enforces these at bytecode level.

### 3.4 Bytecode Specification

Stack-based register machine with object-aware opcodes. Complete opcode table with gas costs specified in Appendix A.

### 3.5 Gas Accounting

- Compute gas: Per-opcode costs, dynamic, adjusted per epoch.
- Storage gas: Per-object-per-epoch rent, based on object size in bytes.
- Gas payment in LGT only.

### 3.6 Module System

Modules bundle Types, Functions, and Constants. Deployed immutably. Public function calls across modules permitted. Type imports allowed.

### 3.7 PublicGood Type Extension

Additional ability tag: PublicGood. Qualifies for automatic storage rent subsidy from Builder's Fund (2% of annual disbursements). Ranked by on-chain interaction.

### 3.8 Early-Era Type Deployment Gate

Years 0-5: New Types require deployment from whitelisted developer addresses. Whitelist managed by VM Council with 30-day timelock. Automatic expiration at block height corresponding to Year 5.

---

## 4. The Firewalled Bridge (Inter-Domain Protocol)

### 4.1 Architectural Overview

The bridge is a protocol-level logical connection between Core state and VM state, mediated by validators but verified independently.

### 4.2 Deposit Path: Core → VM

Step 1: CLock creation on Core.
Step 2: BridgeIn merkle root commitment in Core block header.
Step 3: SPV proof construction (merkle proof of CLock inclusion).
Step 4: Bridge Module verification and Coin object mint in VM.

Invariant: Minted object balance = CLock amount, iff proof is valid.

### 4.3 Withdrawal Path: VM → Core

Step 1: Coin object destruction in VM Bridge Module.
Step 2: Withdrawal event emission and epoch state root commitment.
Step 3: Epoch finalization (mandatory delay: 1 epoch, ~12.8 minutes).
Step 4: Merkle proof of burn inclusion in finalized epoch.
Step 5: CLock destruction and standard UTXO creation on Core.

Invariant: Released UTXO amount = burned object amount, iff proof is valid and epoch is finalized.

### 4.4 Unilateral Close (VM Liveness Failure)

Trigger: No BridgeOut root committed for 10,000 consecutive Core blocks.
Action: Owner-signed transaction with penalty fee.
Fee: 0.1% to Pool A.

### 4.5 Managed Pause Protocol

Initiation: Core Council 5-of-7 vote with published justification.
Effect: Unilateral close countdown frozen.
Maximum duration: 14 days.
Constraint: Cannot be renewed consecutively without LGT holder ratification.

### 4.6 Bridge Light Client Committee (BLCC)

Size: 100 nodes.
Selection: Random from staked-but-not-validating set, rotated each epoch via VRF.
Duty: Independently verify Core block headers, produce BLS threshold signature attestation (80/100 threshold).
Penalty: Invalid attestation results in full stake slashing.
Bribery resistance: Members unknown until epoch ends.

---

## 5. Consensus Mechanism

### 5.1 Unified Dual-Duty Proof-of-Stake

Validators operate as Core Sequencers and VM Executors. Refusing either duty is an attributable liveness fault.

### 5.2 Block Production

Slot-based protocol with random leader selection weighted by stake. Target block time: 12 seconds. Leader proposes, validators attest.

### 5.3 Dual Finality

- Probabilistic finality: ~3 Core confirmations for UTXO transfers.
- Provable finality: BFT gadget seals VM epoch state roots every 64 blocks (~12.8 minutes).
- Epoch transition: Requires 2/3 stake-weighted attestations.

### 5.4 Fork Choice Rule

Heaviest chain by accumulated stake-weighted attestations. Epoch boundary blocks are final and irreversible once sealed.

### 5.5 Validator Activation and Exit

- Activation: Minimum 32,000 LGT stake, activation queue, active after 1 epoch.
- Voluntary exit: Signal exit, cooldown queue (2 epochs), withdraw stake.
- Involuntary exit: Slashing triggers immediate partial or full forfeiture.

---

## 6. Validator Economics and Cryptoeconomic Security

### 6.1 Dual Revenue Pools

Pool A (Core Security Budget):
- Monetary expansion (decaying from 1.5% annually, halving every 8 years)
- CLock creation fees
- Unilateral close penalties
- Distribution: Pro-rata by stake weight

Pool B (VM Execution Marketplace):
- Compute gas fees
- Storage rent
- Priority tips
- Distribution: Pro-rata by execution work performed

### 6.2 Uptime Multiplier

Scalar 0.0–1.0 applied to both pool distributions. Calculated as proportion of successfully completed duties per epoch.

Validator reward = (Pool A share × Uptime) + (Pool B share × Uptime)

### 6.3 Slashing Conditions

Malicious (Full Stake Burned):
- Double-Sequencing: 100% slash
- Double-Execution: 100% slash

Operator Fault (Partial, Delegators Protected):
- Invalid State Root: 10% of self-bonded stake, 3x multiplier
- Liveness Dead Zone: 2% per missed epoch after 5th consecutive

All slashing proceeds burned.

### 6.4 Proposer-Builder Separation (PBS)

Protocol-enforced at VM level. Permissionless builder market. Proposer selects highest-fee valid block. MEV Fee Floor: 25% of priority tips and MEV revenue routed to Public Goods Pool.

### 6.5 Delegator Protection

Operator faults slash only self-bonded stake. Malicious faults slash all stake (self-bonded + delegated).

---

## 7. Governance Architecture

### 7.1 Constitutional Framework

Immutable rules at genesis. Amendment thresholds specified.

### 7.2 Core Council

7 members, 5-of-7 multi-sig. Staggered 4-year terms. Elections every 2 years via ranked-choice voting. Powers: Core parameter adjustment (±50% block size, ±10% CLock fee), Managed Pause initiation. Prohibitions: Supply cap changes, VM interference, firewall modification. Dissolution: 66% LGT holder supermajority.

### 7.3 VM Council

15-25 technical members. 18-month terms. Approval voting. Powers: VM upgrades, gas schedule adjustment, Type whitelist management (early era). Process: 66% internal vote, 30-day timelock, LGT holder veto (33% threshold).

### 7.4 Monetary Commission

3 oversight members. Bicameral appointment (Core Council + VM Council confirmation). Algorithmic mandate: Inflation curve, storage rent formula, slashing coefficients (all hardcoded). Single power: Declare Monetary Emergency (unanimous, published justification, 14-day max, holder ratification required). Penalty for false declaration: Permanent removal, lifetime ban.

### 7.5 LGT Holder Sovereign Veto

Standard veto: 33% staked LGT voting NO within 14-day challenge. Firewall veto: 15% triggers binding referendum, simple majority blocks. Constitutional amendment: 75% active stake participation, 80% approval, 6-month timelock.

### 7.6 Dynamic Participation Quorum

Active stake: Staked or transacted within 4 years. Dormant stake excluded from quorum. Dormancy fee: 2% annual burn.

### 7.7 Random Recall Referendum

Annual. Single randomly selected Council seat. Holder vote to retain or remove. Immediate special election if removed.

---

## 8. Genesis Distribution and Monetary Policy

### 8.1 Total Supply

Maximum: 100,000,000 LGT (effective supply lower due to burns).

| Epoch | Supply | % | Duration | Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| 0: Mining | 20,000,000 | 20% | 2 years | CPU PoW (RandomX) |
| 1: Staking | 25,000,000 | 25% | 2 years | Amplified PoS rewards |
| 2: Treasury | 25,000,000 | 25% | 10 years | Vested multi-sig |
| 3: Bridge | 10,000,000 | 10% | 2 years | TVL-based rewards |
| Reserve | 20,000,000 | 20% | ~140 years | Decaying inflation |

### 8.2 Primordial Proof-of-Work

Algorithm: RandomX v2.0. Reward: Constant, calibrated to exhaust 20M at Month 24. Progressive difficulty per address: 1x (0-1K), 2x (1K-10K), 4x (10K-100K), 8x (100K+). Mining License Bond: 10 LGT per license. Lock: 6 months post-mining.

### 8.3 Builder's Fund Treasury

Multi-sig: 5-of-9 (3 Core Council, 3 VM Council, 3 elected annually). Vesting: Linear over 10 years. Beneficial ownership attestation required for grants >50,000 LGT. Per-owner cap: 5% of annual disbursements. Unspent LGT at Year 10 auto-routed to Pool A.

### 8.4 Permanent Monetary Policy

Asymptotic supply cap: 100M LGT. Inflation decay: 1.5% → 0.75% (Year 8) → 0.375% (Year 16). Deflationary floor: 0.5% minimum effective issuance. Burn sources: Transaction fees, storage rent (portion), slashing proceeds.

---

## 9. Networking and Peer-to-Peer Protocol

### 9.1 Network Stack

Transport: TCP with Noise protocol for encrypted channels. Gossip: libp2p-based with topic separation for Core transactions, VM transactions, and attestations.

### 9.2 Message Types

CoreTransaction, VMTransaction, Attestation, BlockProposal, EpochStateRoot, BridgeAttestation.

### 9.3 Validator Discovery

Bootnode list hardcoded at genesis. On-chain stake registry for peer exchange.

### 9.4 Eclipse Attack Resistance

Minimum outbound connections to diverse IP subnets. Periodic random peer rotation.

---

## 10. Cryptographic Primitives and Parameters

### 10.1 Hash Functions

Blake3: General hashing, merkle trees, ObjectID derivation.
SHA-256: PoW (RandomX requirement).

### 10.2 Signature Schemes

Ed25519: User transactions and validator attestations.
BLS12-381: Threshold signatures (BLCC attestations, BFT finality gadget).

### 10.3 Merkle Tree Structures

Sparse Merkle Trees: UTXO set (Core).
Jellyfish Merkle Trees: VM global state (object storage).

### 10.4 Verifiable Random Function (VRF)

Curve: ECVRF-EDWARDS25519-SHA512-ELL2. Used for validator leader selection and BLCC member selection.

### 10.5 Future Cryptographic Upgrades

Post-quantum signature scheme placeholder (to be specified by Constitutional Amendment). ZK-proof opcode placeholder for future VM opcode additions.

---

## 11. Attack Vectors and Mitigations

| Attack | Mitigation |
| :--- | :--- |
| Double-Signing | 100% slash, burned |
| Bridge State Proof Forgery | BLCC attestation requirement, validator slashing |
| Long-Range Attacks | Weak subjectivity checkpoints via BLCC |
| Nothing-at-Stake | Slashing for conflicting attestations |
| MEV Centralization | Protocol-level PBS, MEV Fee Floor |
| Governance Capture | Staggered terms, random recall, dynamic quorum |
| Epoch 0 Hashrate Rent | Progressive difficulty, Mining License Bond |
| State Bloat | Hard state cap, exponential storage rent near cap |
| Deflationary Spiral | 0.5% minimum issuance floor |
| Delegator Exploitation | Operator fault slashing on self-bond only |

---

## 12. Upgrade Path and Versioning

### 12.1 Semantic Versioning

Major.Minor.Patch. Patch: backward-compatible fixes. Minor: new features, backward-compatible. Major: consensus-breaking changes.

### 12.2 Hard Fork Coordination

Block height activation. On-chain signaling by validators. Minimum 30-day notice.

### 12.3 Constitutional Amendment Process

75% active stake participation, 80% approval, 6-month timelock. Reserved for monetary policy, firewall logic, or governance structure changes.

### 12.4 Deprecation Policy

Features deprecated with 12-month notice. VM opcodes retain support for 24 months post-deprecation.

---

## 13. Formal Definitions and Notation

### 13.1 State Transition Function (Core)

stf_core(state, tx) → state' or ⊥

### 13.2 State Transition Function (VM)

stf_vm(state, tx, gas_limit) → (state', gas_used) or ⊥

### 13.3 Bridge Deposit Invariant

∀ deposit: amount_locked_on_core = amount_minted_in_vm

### 13.4 Bridge Withdrawal Invariant

∀ withdrawal: amount_burned_in_vm = amount_released_on_core ∧ epoch_finalized

### 13.5 Security Budget Invariant

∀ epoch: total_validator_revenue = pool_a_distribution + pool_b_distribution

### 13.6 Slashing Invariant

∀ slash: staked_ltg_decreases ∧ total_ltg_supply_decreases

---

## 14. References

- Nakamoto, S. (2008). Bitcoin: A Peer-to-Peer Electronic Cash System.
- Wood, G. (2014). Ethereum: A Secure Decentralised Generalised Transaction Ledger.
- Move Language Specification (Aptos/Sui).
- RandomX Algorithm Specification.
- Tendermint/Cosmos Consensus Specification.
- Boneh, D., Lynn, B., Shacham, H. (2001). Short Signatures from the Weil Pairing.
- Jellyfish Merkle Tree (Diem).
- Proposer-Builder Separation (Ethereum Research).

---

## 15. Appendices

### Appendix A: Opcode Table (To be specified)
### Appendix B: Gas Schedule (To be specified)
### Appendix C: Genesis Block Specification (To be specified)
### Appendix D: Test Vectors (To be specified)

---

*This Yellowpaper is a living document. Sections marked "To be specified" will be completed during Phase 0 research and simulation. For the high-level architecture and vision, see the [LUGET Litepaper](https://github.com/luget-chain/litepaper).*
