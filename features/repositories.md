# Repository Management

## Overview

Repositories are the core organizational unit in AI Provenance Pro. Each repository represents an AI model with its complete version history, metrics, and provenance information stored immutably on the Sui blockchain.

## Repository Structure

### On-Chain Data

```move
struct Repository {
    id: UID,                           // Unique identifier
    name: String,                      // Repository name
    owner: address,                    // Owner's Sui address
    branches: VecMap<String, ID>,      // Branch name -> Version ID
    versions: Table<ID, VersionNode>,  // All versions
    version_count: u64,                // Total commits
    trust_score: u64,                  // Verification count
    price: u64,                        // Price in MIST (0 = free)
    upstream_author: address,          // Original creator (for forks)
    total_revenue: u64                 // Lifetime earnings
}
```

### Repository Capability (RepoCap)

Ownership is proven via an NFT:

```move
struct RepoCap {
    id: UID,
    repo_id: ID  // Links to Repository
}
```

**Key Properties:**
- Transferable ownership
- Required for write operations
- Cannot be duplicated
- Proves repository control

## Creating Repositories

### CLI Command

```bash
provenance create-repository \
  --name "MyAIModel" \
  --price 0
```

### Parameters

| Parameter | Type | Description | Default |
|-----------|------|-------------|---------|
| `--name` | string | Repository name | Required |
| `--price` | number | Price in MIST | 0 (free) |

### Example Output

```
🏗️  CREATING REPOSITORY

✅ Repository created on blockchain

╔════════════════ SUCCESS ════════════════╗
║                                         ║
║   ✓ REPOSITORY CREATED                  ║
║                                         ║
║   Name: MyAIModel                       ║
║   Price: FREE                           ║
║                                         ║
║   Repository ID:                        ║
║   0xed328706518ac9968a5342b4baa53f6b... ║
║                                         ║
║   Capability ID:                        ║
║   0xb3c2b63a6b7a96b72858edeb001e79b5... ║
║                                         ║
║   Transaction:                          ║
║   8E9rncCUa6n5zRQ139xUnSoYKbP64Nu7...   ║
║                                         ║
╚═════════════════════════════════════════╝
```

### Programmatic Creation

```typescript
import { Transaction } from "@mysten/sui/transactions";
import { SuiClient } from "@mysten/sui/client";

async function createRepository(
  client: SuiClient,
  keypair: Ed25519Keypair,
  packageId: string,
  name: string,
  price: bigint
) {
  const tx = new Transaction();
  tx.setGasBudget(100_000_000n);

  const encoder = new TextEncoder();
  const nameBytes = Array.from(encoder.encode(name));

  tx.moveCall({
    target: `${packageId}::version_fs::create_repository`,
    arguments: [
      tx.pure.vector("u8", nameBytes),
      tx.pure.u64(price),
    ],
  });

  const result = await client.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx,
    options: {
      showEffects: true,
      showEvents: true,
      showObjectChanges: true,
    },
  });

  return result;
}
```

## Repository Properties

### Name

- **Format**: UTF-8 string
- **Length**: 1-256 characters
- **Mutable**: No (immutable after creation)
- **Best Practices**:
  - Use descriptive names: `GPT-4-Medical-Fine-Tuned`
  - Include version: `BERT-v2.0-Quantized`
  - Avoid special characters

### Price

- **Unit**: MIST (1 SUI = 1,000,000,000 MIST)
- **Range**: 0 to 2^64-1
- **Mutable**: No (set at creation)
- **Examples**:
  - Free: `0`
  - 0.01 SUI: `10000000`
  - 1 SUI: `1000000000`
  - 10 SUI: `10000000000`

### Trust Score

- **Initial Value**: 0
- **Increment**: +1 per verification
- **Maximum**: 2^64-1 (practically unlimited)
- **Levels**:
  - 0-49: 🥉 BRONZE (Unverified)
  - 50-99: 🥈 SILVER (Verified)
  - 100+: 🥇 GOLD (Highly Verified)

### Upstream Author

- **Purpose**: Track original creator for forks
- **Value**: `0x0` for original repositories
- **Immutable**: Cannot be changed after fork
- **Royalty**: 5% of sales go to upstream author

## Repository Operations

### View Repository Details

```bash
# Using certificate command
provenance certificate --repo <REPO_ID>

# Using inspect command
provenance inspect --repo <REPO_ID>
```

### Query Repository

```typescript
const repoObject = await client.getObject({
  id: repoId,
  options: { showContent: true, showOwner: true }
});

const fields = (repoObject.data.content as any).fields;

console.log('Name:', fields.name);
console.log('Owner:', fields.owner);
console.log('Trust Score:', fields.trust_score);
console.log('Price:', fields.price);
console.log('Version Count:', fields.version_count);
```

### List All Repositories

```bash
# View marketplace
provenance storefront
```

**Output:**
```
┌─────────────────────┬──────────────┬────────┬───────┬─────────┐
│ MODEL NAME          │ AUTHOR       │ SIZE   │ TRUST │ PRICE   │
├─────────────────────┼──────────────┼────────┼───────┼─────────┤
│ GPT-4-Medical       │ 0xaedc...    │ 2.5 GB │ 125   │ 10 SUI  │
│ BERT-Quantized      │ 0x3819...    │ 500 MB │ 87    │ FREE    │
│ LLaMA-Fine-Tuned    │ 0x649f...    │ 1.2 GB │ 156   │ 5 SUI   │
└─────────────────────┴──────────────┴────────┴───────┴─────────┘
```

## Repository Lifecycle

### 1. Creation

```bash
provenance create-repository --name "Model" --price 0
```

**State**: Empty repository with no versions

### 2. First Commit

```bash
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --branch main \
  --file model.bin
```

**State**: Repository with 1 version on main branch

### 3. Verification

```bash
provenance verify --repo <REPO_ID>
```

**State**: Trust score incremented

### 4. Additional Commits

```bash
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --branch main \
  --file model-v2.bin
```

**State**: Multiple versions, DAG structure

### 5. Forking

```bash
provenance fork --from <REPO_ID> --name "Fork" --price 1000000000
```

**State**: New repository with upstream_author set

## Access Control

### Owner Permissions

Only the owner (holder of RepoCap) can:
- Create commits
- Create branches
- Verify reproducibility
- Transfer ownership

### Public Permissions

Anyone can:
- View repository details
- Query version history
- Fork repository
- Purchase access (if priced)

### Verification

```move
// In smart contract
assert!(repo.owner == tx_context::sender(ctx), ENotOwner);
```

## Repository Events

### RepositoryCreated

```move
public struct RepositoryCreated has copy, drop {
    repo_id: ID,
    owner: address,
    name: String,
}
```

### Query Events

```typescript
const events = await client.queryEvents({
  query: {
    MoveEventType: `${packageId}::version_fs::RepositoryCreated`
  },
  limit: 100
});

events.data.forEach(event => {
  const data = event.parsedJson;
  console.log('Repository:', data.repo_id);
  console.log('Owner:', data.owner);
  console.log('Name:', data.name);
});
```

## Best Practices

### Naming Conventions

```bash
# Good names
provenance create-repository --name "GPT-4-Medical-Diagnosis"
provenance create-repository --name "BERT-v2.0-Sentiment-Analysis"
provenance create-repository --name "LLaMA-7B-Quantized-int8"

# Avoid
provenance create-repository --name "model"
provenance create-repository --name "test123"
provenance create-repository --name "my_model_final_v2_FINAL"
```

### Pricing Strategy

```bash
# Free for open-source
provenance create-repository --name "OpenModel" --price 0

# Research/Academic (low price)
provenance create-repository --name "ResearchModel" --price 100000000  # 0.1 SUI

# Commercial (market rate)
provenance create-repository --name "CommercialModel" --price 10000000000  # 10 SUI

# Premium (high value)
provenance create-repository --name "PremiumModel" --price 100000000000  # 100 SUI
```

### Repository Organization

```bash
# Development
provenance create-repository --name "Model-Dev" --price 0

# Staging
provenance create-repository --name "Model-Staging" --price 0

# Production
provenance create-repository --name "Model-Prod" --price 5000000000
```

## Advanced Topics

### Repository Metadata

Store additional metadata in commit messages:

```bash
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --message "v2.0: Added dropout layers, improved accuracy by 3%, trained on 10M samples"
```

### Multi-Branch Strategy

```bash
# Main branch for stable releases
provenance commit --repo <ID> --cap <CAP> --branch main --file stable.bin

# Dev branch for experiments
provenance commit --repo <ID> --cap <CAP> --branch dev --file experimental.bin

# Feature branches
provenance commit --repo <ID> --cap <CAP> --branch feature-dropout --file dropout.bin
```

### Repository Analytics

```typescript
async function getRepositoryStats(repoId: string) {
  const repo = await client.getObject({ id: repoId, options: { showContent: true } });
  const fields = (repo.data.content as any).fields;
  
  return {
    name: fields.name,
    versionCount: parseInt(fields.version_count),
    trustScore: parseInt(fields.trust_score),
    revenue: parseInt(fields.total_revenue),
    isForked: fields.upstream_author !== '0x0'
  };
}
```

## Troubleshooting

### Repository Not Found

```bash
# Verify repository ID
provenance storefront

# Check on explorer
# https://suiexplorer.com/object/<REPO_ID>?network=testnet
```

### Permission Denied

```bash
# Ensure you have the RepoCap
# Check wallet address matches owner
# Verify SUI_PRIVATE_KEY is correct
```

### Cannot Create Repository

```bash
# Check balance
sui client gas

# Get testnet tokens
# Visit: https://faucet.sui.io/
```

## Related Documentation

- [Model Versioning](./versioning.md)
- [Fork & Royalties](./fork-royalties.md)
- [Marketplace](./marketplace.md)
- [CLI Reference](../cli/create-repository.md)
