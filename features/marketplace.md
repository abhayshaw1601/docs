# Marketplace & Discovery

## Overview

The AI Provenance Pro marketplace enables discovery, browsing, and purchasing of AI models with built-in provenance verification and automatic royalty distribution.

## Browsing the Marketplace

### Storefront Command

```bash
provenance storefront
```

**Output:**
```
┌──────────────────────┬───────────────┬─────────┬───────┬──────────┐
│ MODEL NAME           │ AUTHOR        │ SIZE    │ TRUST │ PRICE    │
├──────────────────────┼───────────────┼─────────┼───────┼──────────┤
│ GPT-4-Medical        │ 0xaedc8923... │ 2.5 GB  │ 125   │ 10 SUI   │
│ BERT-Sentiment       │ 0x3819caed... │ 500 MB  │ 87    │ FREE     │
│ LLaMA-Fine-Tuned     │ 0x649f94a2... │ 1.2 GB  │ 156   │ 5 SUI    │
│ ResNet-Medical       │ 0xaedc8923... │ 800 MB  │ 92    │ 2 SUI    │
│ Transformer-Legal    │ 0x3819caed... │ 1.5 GB  │ 45    │ FREE     │
└──────────────────────┴───────────────┴─────────┴───────┴──────────┘

📊 Total Models: 5
```

### Marketplace Features

**Display Information:**
- Model name
- Author (truncated address)
- Total size
- Trust score (color-coded)
- Price (FREE or SUI amount)

**Trust Score Colors:**
- 🟢 Green: ≥100 (GOLD)
- 🟡 Yellow: 50-99 (SILVER)
- 🔴 Red: <50 (BRONZE)

## Model Discovery

### Search by Trust Score

```typescript
async function findHighTrustModels(minScore: number) {
  const events = await client.queryEvents({
    query: {
      MoveEventType: `${packageId}::version_fs::RepositoryCreated`
    },
    limit: 100
  });

  const repos = await Promise.all(
    events.data.map(async (event) => {
      const repoId = event.parsedJson.repo_id;
      const repo = await client.getObject({
        id: repoId,
        options: { showContent: true }
      });
      return repo;
    })
  );

  return repos.filter(repo => {
    const fields = (repo.data.content as any).fields;
    return parseInt(fields.trust_score) >= minScore;
  });
}
```

### Filter by Price

```typescript
async function findFreeModels() {
  // Query all repositories
  const repos = await getAllRepositories();
  
  // Filter by price = 0
  return repos.filter(repo => {
    const fields = (repo.data.content as any).fields;
    return parseInt(fields.price) === 0;
  });
}
```

### Search by Author

```typescript
async function findModelsByAuthor(authorAddress: string) {
  const repos = await getAllRepositories();
  
  return repos.filter(repo => {
    const fields = (repo.data.content as any).fields;
    return fields.owner === authorAddress;
  });
}
```

## Model Details

### Inspect Model

```bash
provenance inspect --repo <REPO_ID>
```

**Output:**
```
📊 REPOSITORY DETAILS

Name: GPT-4-Medical
Owner: 0xaedc8923f06ab9e677377bfbebc527d806dd59a6f987555b6b192632d7f750cb
Trust Score: 125 🥇 GOLD
Price: 10 SUI
Total Revenue: 50 SUI

Versions: 15
Latest Version: 0x50d5c56bd7e011...
Branch: main
Last Updated: 2024-01-15

Dependencies:
├─> Medical-Dataset (0x123...)
└─> GPT-Base-Model (0x789...)

Metrics (Latest):
  Accuracy: 98.5%
  Loss: 0.02
  F1-Score: 0.92
```

### View Version History

```bash
provenance log --repo-id <REPO_ID>
```

Shows complete commit history with metrics evolution.

### Check Provenance

```bash
provenance certificate --repo <REPO_ID>
```

Displays:
- Cryptographic certificate
- Trust score and level
- Verification history
- Upstream author (if forked)
- Certificate hash

## Purchasing Models

### Free Models

```bash
# Simply download
provenance pull --repo <REPO_ID> --output ./model
```

### Paid Models

```bash
# Purchase access (automatic payment)
provenance pull --repo <REPO_ID> --output ./model
```

**Payment Flow:**
```
Buyer
    │
    ├─> 1. Check price
    │       └─> Query repository.price
    │
    ├─> 2. Initiate purchase
    │       └─> buy_access transaction
    │
    ├─> 3. Payment split
    │       ├─> 95% to current owner
    │       └─> 5% to upstream author (if forked)
    │
    └─> 4. Download model
            └─> Retrieve shards from Walrus
```

### Purchase with SDK

```typescript
async function purchaseModel(repoId: string) {
  // 1. Get repository details
  const repo = await client.getObject({
    id: repoId,
    options: { showContent: true }
  });
  
  const fields = (repo.data.content as any).fields;
  const price = BigInt(fields.price);
  
  if (price === 0n) {
    console.log('Model is free!');
    return;
  }
  
  // 2. Create purchase transaction
  const tx = new Transaction();
  tx.setGasBudget(100_000_000n);
  
  const [coin] = tx.splitCoins(tx.gas, [price]);
  
  tx.moveCall({
    target: `${packageId}::version_fs::buy_access`,
    arguments: [
      tx.object(repoId),
      coin
    ]
  });
  
  // 3. Execute transaction
  const result = await client.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx
  });
  
  console.log('Purchase successful!');
  console.log('Transaction:', result.digest);
}
```

## Listing Your Models

### Set Pricing

```bash
# Free model
provenance create-repository --name "OpenModel" --price 0

# Paid model (1 SUI)
provenance create-repository --name "PremiumModel" --price 1000000000
```

### Build Trust Score

```bash
# Run multiple verifications
for i in {1..100}; do
  provenance verify --repo <REPO_ID>
done
```

### Optimize Listing

**Best Practices:**
1. **Descriptive Name**: `GPT-4-Medical-Diagnosis` not `model1`
2. **High Trust Score**: Aim for GOLD (100+)
3. **Complete Metrics**: Include all performance metrics
4. **Clear Documentation**: Detailed commit messages
5. **Regular Updates**: Commit improvements frequently

## Marketplace Analytics

### Revenue Tracking

```typescript
async function getRevenueStats(repoId: string) {
  const repo = await client.getObject({
    id: repoId,
    options: { showContent: true }
  });
  
  const fields = (repo.data.content as any).fields;
  
  return {
    totalRevenue: parseInt(fields.total_revenue),
    price: parseInt(fields.price),
    salesCount: Math.floor(
      parseInt(fields.total_revenue) / parseInt(fields.price)
    )
  };
}
```

### Query Purchase Events

```typescript
const events = await client.queryEvents({
  query: {
    MoveEventType: `${packageId}::version_fs::AccessPurchased`
  },
  limit: 100
});

events.data.forEach(event => {
  const data = event.parsedJson;
  console.log('Buyer:', data.buyer);
  console.log('Amount:', data.amount, 'MIST');
  console.log('Timestamp:', new Date(data.timestamp));
});
```

### Royalty Tracking

```typescript
const royaltyEvents = await client.queryEvents({
  query: {
    MoveEventType: `${packageId}::version_fs::RoyaltyPaid`
  },
  limit: 100
});

let totalRoyalties = 0;
royaltyEvents.data.forEach(event => {
  const data = event.parsedJson;
  totalRoyalties += parseInt(data.amount);
});

console.log('Total Royalties Earned:', 
  totalRoyalties / 1_000_000_000, 'SUI');
```

## Marketplace Events

### RepositoryCreated

```move
public struct RepositoryCreated has copy, drop {
    repo_id: ID,
    owner: address,
    name: String,
}
```

### AccessPurchased

```move
public struct AccessPurchased has copy, drop {
    repo_id: ID,
    buyer: address,
    amount: u64,
    timestamp: u64,
}
```

### RoyaltyPaid

```move
public struct RoyaltyPaid has copy, drop {
    repo_id: ID,
    upstream_author: address,
    amount: u64,
}
```

## Marketplace Statistics

### Global Stats

```typescript
async function getMarketplaceStats() {
  const repos = await getAllRepositories();
  
  let totalModels = 0;
  let totalRevenue = 0;
  let totalVerifications = 0;
  let freeModels = 0;
  let paidModels = 0;
  
  repos.forEach(repo => {
    const fields = (repo.data.content as any).fields;
    totalModels++;
    totalRevenue += parseInt(fields.total_revenue);
    totalVerifications += parseInt(fields.trust_score);
    
    if (parseInt(fields.price) === 0) {
      freeModels++;
    } else {
      paidModels++;
    }
  });
  
  return {
    totalModels,
    totalRevenue: totalRevenue / 1_000_000_000, // Convert to SUI
    totalVerifications,
    freeModels,
    paidModels,
    averageTrustScore: totalVerifications / totalModels
  };
}
```

## Best Practices

### For Sellers

```bash
# 1. Build trust before pricing
provenance create-repository --name "Model" --price 0
# Run 100+ verifications
# Then fork with price

# 2. Competitive pricing
# Research similar models
provenance storefront

# 3. Regular updates
# Commit improvements frequently
provenance commit --message "Improved accuracy by 2%"

# 4. Complete documentation
# Include all metrics and dependencies
```

### For Buyers

```bash
# 1. Check trust score
provenance certificate --repo <REPO_ID>

# 2. Review version history
provenance log --repo-id <REPO_ID>

# 3. Inspect dependencies
provenance inspect --repo <REPO_ID>

# 4. Compare options
provenance storefront

# 5. Verify provenance
# Check upstream author for forks
```

## Advanced Features

### Custom Marketplace UI

```typescript
// Build custom marketplace interface
async function buildMarketplace() {
  const repos = await getAllRepositories();
  
  const marketplace = repos.map(repo => {
    const fields = (repo.data.content as any).fields;
    return {
      id: repo.data.objectId,
      name: fields.name,
      owner: fields.owner,
      price: parseInt(fields.price),
      trustScore: parseInt(fields.trust_score),
      revenue: parseInt(fields.total_revenue),
      isForked: fields.upstream_author !== '0x0'
    };
  });
  
  // Sort by trust score
  marketplace.sort((a, b) => b.trustScore - a.trustScore);
  
  return marketplace;
}
```

### Price Recommendations

```typescript
function recommendPrice(
  modelSize: number,
  trustScore: number,
  accuracy: number
): number {
  // Base price on size (per GB)
  const sizeGB = modelSize / (1024 * 1024 * 1024);
  let price = sizeGB * 1_000_000_000; // 1 SUI per GB
  
  // Adjust for trust score
  if (trustScore >= 100) price *= 2;
  else if (trustScore >= 50) price *= 1.5;
  
  // Adjust for accuracy
  if (accuracy >= 99) price *= 2;
  else if (accuracy >= 95) price *= 1.5;
  
  return Math.floor(price);
}
```

## Related Documentation

- [Repository Management](./repositories.md)
- [Fork & Royalties](./fork-royalties.md)
- [Model Purchasing](../guides/purchasing.md)
- [CLI: storefront command](../cli/storefront.md)
