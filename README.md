# Aegis-ZeroKnowledge-Rollup 🛡️🔐

![Architecture](https://img.shields.io/badge/Architecture-Layer--2%20Blockchain-blue)
![Language](https://img.shields.io/badge/Prover-Rust%202021-orange)
![Language](https://img.shields.io/badge/Smart%20Contract-Solidity-black)

A **Layer-2 zk-Rollup** scaling solution for Ethereum.

Aegis solves the blockchain scalability trilemma (Decentralization, Security, Scalability) by moving computation off-chain while keeping data verification on-chain using Zero-Knowledge Proofs (zk-SNARKs).

## 🚀 System Architecture

```mermaid
graph TD
    subgraph Layer 2 - Aegis Off-Chain Network
        Users[Millions of Users]
        Sequencer[Rust Sequencer]
        Prover[Rust zk-SNARK Prover]
    end
    
    subgraph Layer 1 - Ethereum Mainnet
        Verifier[AegisVerifier.sol]
    end
    
    Users -->|Send Tx| Sequencer
    Sequencer -->|Batch 10,000 Txs| Prover
    Prover -->|Generate ZK Proof & New State Root| Verifier
    Verifier -->|Verify Math & Update State| Verifier
```

### Core Components
1. **The Sequencer & Prover (`prover/`):** A high-performance Rust application. It takes 10,000 transactions, computes the new Merkle State Root, and generates a highly complex cryptographic proof (zk-SNARK) that proves the computation was done correctly *without* revealing the individual transactions.
2. **The L1 Verifier (`contracts/Verifier.sol`):** An Ethereum smart contract. Instead of processing 10,000 transactions (which would cost thousands of dollars in gas fees), it simply verifies the zk-SNARK proof using elliptic curve pairings. If the math checks out, it finalizes all 10,000 transactions for the cost of just 1.

## 🛠️ Build & Simulation

```bash
cd prover
cargo build --release
cargo run --release
```

## 👨‍💻 Author
**Abdulkadir Turan** - Cryptography & Web3 Engineer

## 📜 License
MIT License.
