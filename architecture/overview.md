# System Architecture

## Overview

AI Provenance Pro is built on a three-layer architecture that combines blockchain immutability, decentralized storage, and cryptographic verification to create a trustless provenance system for AI models.

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  CLI Tools   │  │  TypeScript  │  │   Web UI     │      │
│  │              │  │     SDK      │  │  (Future)    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Blockchain Layer (Sui)                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           version_fs Smart Contract                   │   │
│  │  • Repository Management                              │   │
│  │  • Version Control (DAG)                              │   │
│  │  • Trust Scoring                                      │   │
│  │  • Royalty Distribution                               │   │
│  │  • Access Control                                     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              Storage Layer (Walrus Network)                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Decentralized Blob Storage                  │   │
│  │  • Model Sharding                                     │   │
│  │  • Redundant Storage                                  │   │
│  │  • Content Addressing                                 │   │
│  │  • Erasure Coding                                     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Component Interaction Flow

### 1. Model Commit Flow

```
Developer
    │
    ├─> CLI: commit command
    │       │
    │       ├─> Shard model file (100MB chunks)
    │       │       │
    │       │       └─> Walrus: Upload shards
    │       │               │
    │       │               └─> Returns: Blob IDs
    │       │
    │       └─> Sui: Create version transaction
    │               │
    │               ├─> Store: Blob IDs, metrics, metadata
    │               └─> Emit: NewCommit event
    │
    └─> Result: Version ID + Transaction digest
```

### 2. Verification Flow

```
Verifier
    │
    ├─> CLI: verify command
    │       │
    │       ├─> Generate Ed25519 signature
    │       │       │
    │       │       └─> SHA256(repo_id + version_id + timestamp)
    │       │
    │       └─> Sui: verify_reproducibility transaction
    │               │
    │               ├─> Validate signature (64 bytes)
    │               ├─> Increment trust_score
    │               └─> Emit: ReproducibilityVerified event
    │
    └─> Result: Updated trust score
```

### 3. Fork & Purchase Flow

```
User B (Buyer)
    │
    ├─> CLI: fork command
    │       │
    │       └─> Sui: fork_repository transaction
    │               │
    │               ├─> Create new Repository
    │               ├─> Set upstream_author = Original Owner
    │               └─> Emit: RepositoryCreated event
    │
    ├─> CLI: buy_access command
    │       │
    │       └─> Sui: buy_access transaction
    │               │
    │               ├─> Split payment: 95% owner, 5% upstream
    │               ├─> Transfer coins
    │               └─> Emit: AccessPurchased, RoyaltyPaid events
    │
    └─> Result: Access granted + Royalty paid
```

## Data Flow

### On-Chain Data (Sui Blockchain)

**Repository Object:**
```move
struct Repository {
    id: UID,
    name: String,
    owner: address,
    branches: VecMap<String, ID>,      // branch_name -> version_id
    versions: Table<ID, VersionNode>,  // version_id -> VersionNode
    version_count: u64,
    trust_score: u64,
    price: u64,                        // in MIST
    upstream_author: address,          // for forks
    total_revenue: u64
}
```

**VersionNode:**
```move
struct VersionNode {
    root_blob_id: String,              // Primary blob ID
    parents: vector<ID>,               // Parent version IDs (DAG)
    author: address,
    timestamp: u64,
    message: String,
    version_id: ID,
    metrics: VecMap<String, String>,   // AI metrics
    model_shards: vector<String>,      // Walrus blob IDs
    dependencies: vector<ID>,          // Dependency repo IDs
    shard_count: u64,
    total_size_bytes: u64
}
```

### Off-Chain Data (Walrus Storage)

**Shard Structure:**
```typescript
interface ShardInfo {
    index: number,           // Shard sequence number
    blobId: string,         // Walrus blob ID
    sizeBytes: number,      // Shard size
    sha256: string          // Content hash
}
```

## Security Model

### 1. Ownership & Access Control

- **RepoCap NFT**: Proves repository ownership
- **Address-based permissions**: Only owner can commit/modify
- **Immutable attribution**: upstream_author cannot be changed

### 2. Cryptographic Verification

- **Ed25519 signatures**: TEE-style verification
- **SHA256 hashing**: Content integrity
- **Blockchain finality**: Tamper-proof history

### 3. Economic Security

- **Gas fees**: Spam prevention
- **Trust scoring**: Reputation system
- **Automatic royalties**: Enforced by smart contract

## Scalability

### Horizontal Scaling

- **Sharding**: Models split into 100MB chunks
- **Parallel uploads**: Concurrent shard uploads
- **Distributed storage**: Walrus network redundancy

### Performance Characteristics

| Operation | Time | Gas Cost |
|-----------|------|----------|
| Create Repository | ~2s | ~0.01 SUI |
| Commit (1GB model) | ~30s | ~0.05 SUI |
| Verify | ~3s | ~0.01 SUI |
| Fork | ~2s | ~0.01 SUI |
| Purchase | ~2s | ~0.01 SUI + price |

## Integration Points

### 1. Sui Blockchain

- **Network**: Testnet (production: Mainnet)
- **RPC**: `https://fullnode.testnet.sui.io:443`
- **Package ID**: Deployed smart contract address
- **SDK**: `@mysten/sui` v1.45.0+

### 2. Walrus Storage

- **Publisher**: `https://publisher.walrus-testnet.walrus.space`
- **Aggregator**: `https://aggregator.walrus-testnet.walrus.space`
- **Epochs**: 5 (storage duration)
- **Redundancy**: Erasure coding across nodes

### 3. Client Applications

- **CLI**: Node.js-based command-line interface
- **SDK**: TypeScript library for programmatic access
- **Web UI**: (Future) Browser-based interface

## Deployment Architecture

```
Production Environment:
┌─────────────────────────────────────────────────────────┐
│  Sui Mainnet                                            │
│  ├─> Smart Contract (version_fs)                        │
│  └─> Shared Objects (Repositories)                      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Walrus Mainnet                                         │
│  ├─> Storage Nodes (Distributed)                        │
│  └─> Blob Objects (Model Shards)                        │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Client Infrastructure                                   │
│  ├─> CLI Tools (npm package)                            │
│  ├─> TypeScript SDK (library)                           │
│  └─> Web Interface (hosted)                             │
└─────────────────────────────────────────────────────────┘
```

## Monitoring & Observability

### On-Chain Events

All operations emit events for tracking:

- `RepositoryCreated`: New repository
- `NewCommit`: Version committed
- `ReproducibilityVerified`: Verification completed
- `AccessPurchased`: Model purchased
- `RoyaltyPaid`: Royalty distributed

### Metrics

- Total repositories
- Total commits
- Total verifications
- Total revenue
- Average trust score

## Future Enhancements

1. **Layer 2 Scaling**: Move frequent operations off-chain
2. **IPFS Integration**: Additional storage backend
3. **Zero-Knowledge Proofs**: Privacy-preserving verification
4. **Cross-Chain Bridge**: Multi-blockchain support
5. **AI Model Registry**: Searchable model catalog
