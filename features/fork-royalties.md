# Fork & Royalty System

## Overview

The fork and royalty system ensures fair attribution and compensation for AI model creators. When a repository is forked, the original creator's address is permanently recorded, and they automatically receive 5% of all future sales.

## How Forking Works

### Fork Operation

```bash
provenance fork \
  --from <ORIGINAL_REPO_ID> \
  --name "MyForkedModel" \
  --price 1000000000  # 1 SUI
```

### What Happens

1. **New Repository Created**: Complete copy with new ID
2. **Upstream Author Locked**: Original creator's address recorded
3. **Independent Ownership**: Forker becomes new owner
4. **Automatic Royalties**: 5% of sales route to original creator

### Smart Contract Logic

```move
public entry fun fork_repository(
    original_repo: &Repository,
    new_name: vector<u8>,
    price: u64,
    ctx: &mut TxContext
) {
    let repo_uid = object::new(ctx);
    let repo_id = object::uid_to_inner(&repo_uid);
    
    let forked_repository = Repository {
        id: repo_uid,
        name: string::utf8(new_name),
        owner: tx_context::sender(ctx),
        branches: vec_map::empty(),
        versions: table::new(ctx),
        version_count: 0,
        trust_score: 0,
        price,
        upstream_author: original_repo.owner,  // LOCKED
        total_revenue: 0,
    };
    
    transfer::share_object(forked_repository);
}
```

## Royalty Distribution

### Payment Split

When someone purchases access to a forked repository:

```
Total Payment: 1 SUI (1,000,000,000 MIST)
├─> Current Owner: 0.95 SUI (950,000,000 MIST) - 95%
└─> Upstream Author: 0.05 SUI (50,000,000 MIST) - 5%
```

### Smart Contract Implementation

```move
public fun calculate_royalty_split(
    price: u64,
    upstream_author: address
): (u64, u64) {
    if (upstream_author == @0x0) {
        // No upstream author: 100% to current owner
        (price, 0)
    } else {
        let royalty_amount = price / 20; // 5% royalty
        let owner_amount = price - royalty_amount;
        (owner_amount, royalty_amount)
    }
}
```

### Purchase Flow

```move
public entry fun buy_access(
    repo: &mut Repository,
    mut payment: Coin<SUI>,
    ctx: &mut TxContext
) {
    // Verify price
    assert!(repo.price > 0, EZeroPricePurchase);
    assert!(coin::value(&payment) >= repo.price, EInsufficientPayment);

    // Calculate split
    let (owner_amount, royalty_amount) = 
        calculate_royalty_split(repo.price, repo.upstream_author);

    // Pay royalty to upstream author
    if (royalty_amount > 0) {
        let royalty_coin = coin::split(&mut payment, royalty_amount, ctx);
        transfer::public_transfer(royalty_coin, repo.upstream_author);
        
        event::emit(RoyaltyPaid {
            repo_id: object::uid_to_inner(&repo.id),
            upstream_author: repo.upstream_author,
            amount: royalty_amount,
        });
    }

    // Pay owner
    let owner_coin = coin::split(&mut payment, owner_amount, ctx);
    transfer::public_transfer(owner_coin, repo.owner);

    // Update revenue
    repo.total_revenue = repo.total_revenue + repo.price;
}
```

## CLI Usage

### Fork a Repository

```bash
provenance fork \
  --from 0xed328706518ac9968a5342b4baa53f6b9d201a1942af46af38d3b1acaa632279 \
  --name "ImprovedGPT" \
  --price 5000000000
```

**Output:**
```
🔱 FORKING REPOSITORY

✅ Fork created
   Transaction: AFv4ugyyRBoRq9aXrD3ChFcH2tn2kB2wL6M1mMTY18QW
   Forked Repository ID: 0x6347f5a6575cf96631949d6c77664e1a274df16f0ce6342098dad358660a1c2a

╔════════════════════ PROVENANCE LOCKED ═══════════════════╗
║                                                          ║
║  ⚠️  UPSTREAM AUTHOR LOCKED                              ║
║                                                          ║
║  Original Author: 0xaedc8923f06ab9e677377bfbebc527...   ║
║                                                          ║
║  All sales of this forked repository will automatically  ║
║  route 5% royalties back to the original author.         ║
║  This attribution is permanent and cannot be removed.    ║
║                                                          ║
╚══════════════════════════════════════════════════════════╝
```

### View Fork Attribution

```bash
provenance certificate --repo <FORKED_REPO_ID>
```

**Output:**
```
╔══════════════════ PROVENANCE CERTIFICATE ══════════════════╗
║                                                            ║
║   Repository Name:   ImprovedGPT                           ║
║   Owner Address:     0x649f94a2fe15e22799ccaa37589d5fd1... ║
║   Upstream Author:   0xaedc8923f06ab9e677377bfbebc527...   ║
║                      ↑ Original Creator (receives 5%)      ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝

╔════════════════════ FORKED REPOSITORY ═════════════════════╗
║                                                            ║
║  ⚠️  This repository is a fork. Original author:           ║
║     0xaedc8923f06ab9e677377bfbebc527...                    ║
║                                                            ║
║  5% of all sales automatically route to original author.   ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝
```

## Use Cases

### 1. Model Improvement

Developer A creates base model, Developer B improves it:

```bash
# Developer A creates original
provenance create-repository --name "BaseGPT" --price 0

# Developer B forks and improves
provenance fork --from <A_REPO_ID> --name "ImprovedGPT" --price 10000000000

# Developer C buys from B
# Result: B gets 9.5 SUI, A gets 0.5 SUI automatically
```

### 2. Commercial Licensing

Open-source model commercialized:

```bash
# Original: Free open-source
provenance create-repository --name "OpenModel" --price 0

# Fork: Commercial version
provenance fork --from <OPEN_ID> --name "CommercialModel" --price 50000000000

# Every sale: Original creator gets 2.5 SUI royalty
```

### 3. Model Variants

Creating specialized versions:

```bash
# Base model
provenance create-repository --name "GPT-Base" --price 1000000000

# Medical variant
provenance fork --from <BASE_ID> --name "GPT-Medical" --price 5000000000

# Legal variant
provenance fork --from <BASE_ID> --name "GPT-Legal" --price 5000000000

# Both variants pay 5% royalty to base model creator
```

## Royalty Events

### RoyaltyPaid Event

```move
public struct RoyaltyPaid has copy, drop {
    repo_id: ID,
    upstream_author: address,
    amount: u64,
}
```

### Query Royalty Payments

```typescript
const events = await client.queryEvents({
  query: {
    MoveEventType: `${packageId}::version_fs::RoyaltyPaid`
  },
  limit: 100
});

let totalRoyalties = 0;
events.data.forEach(event => {
  const data = event.parsedJson;
  console.log('Repository:', data.repo_id);
  console.log('Recipient:', data.upstream_author);
  console.log('Amount:', data.amount, 'MIST');
  totalRoyalties += parseInt(data.amount);
});

console.log('Total Royalties Paid:', totalRoyalties / 1_000_000_000, 'SUI');
```

## Economic Model

### Revenue Sharing

```
Original Creator (Alice)
    │
    ├─> Creates "BaseModel" (Free)
    │
    └─> Bob forks → "ImprovedModel" (10 SUI)
            │
            ├─> Charlie buys → Bob: 9.5 SUI, Alice: 0.5 SUI
            ├─> David buys → Bob: 9.5 SUI, Alice: 0.5 SUI
            └─> Eve buys → Bob: 9.5 SUI, Alice: 0.5 SUI
            
Alice's passive income: 1.5 SUI (from 3 sales)
Bob's revenue: 28.5 SUI (from 3 sales)
```

### Multi-Level Forks

```
Alice (Original)
    │
    └─> Bob forks (Price: 10 SUI)
            │
            └─> Charlie forks Bob's fork (Price: 15 SUI)
                    │
                    └─> David buys from Charlie
                        
Payment Distribution:
- Charlie: 14.25 SUI (95% of 15 SUI)
- Bob: 0.75 SUI (5% of 15 SUI)
- Alice: 0 SUI (only direct forks pay royalty)
```

**Note**: Royalties only go one level up (to immediate upstream author).

## Best Practices

### For Original Creators

```bash
# 1. Create high-quality base models
provenance create-repository --name "HighQualityBase" --price 0

# 2. Build trust score
for i in {1..100}; do provenance verify --repo <ID>; done

# 3. Document thoroughly
provenance commit --message "Detailed documentation and usage examples"

# 4. Enable forking by keeping price reasonable or free
```

### For Forkers

```bash
# 1. Add significant value
# - Improve accuracy
# - Add new features
# - Optimize performance

# 2. Price appropriately
# Consider: original price + your added value

# 3. Acknowledge original creator
provenance commit --message "Based on BaseModel by Alice, improved accuracy by 5%"

# 4. Build your own trust score
provenance verify --repo <FORKED_ID>
```

### For Buyers

```bash
# 1. Check fork attribution
provenance certificate --repo <ID>

# 2. Verify trust scores
# Original: High trust score = quality
# Fork: Check improvements

# 3. Compare prices
provenance storefront

# 4. Review version history
provenance log --repo-id <ID>
```

## Security & Immutability

### Upstream Author Cannot Be Changed

```move
// This field is set once and never modified
upstream_author: address,  // IMMUTABLE
```

### Verification

```typescript
async function verifyForkAttribution(repoId: string) {
  const repo = await client.getObject({
    id: repoId,
    options: { showContent: true }
  });
  
  const fields = (repo.data.content as any).fields;
  const upstreamAuthor = fields.upstream_author;
  
  if (upstreamAuthor === '0x0') {
    console.log('✅ Original repository (not a fork)');
  } else {
    console.log('🔱 Forked repository');
    console.log('   Original creator:', upstreamAuthor);
    console.log('   Royalty: 5% of all sales');
  }
}
```

## Troubleshooting

### Fork Failed

**Error**: "Repository not found"
```bash
# Verify original repository exists
provenance certificate --repo <ORIGINAL_ID>
```

**Error**: "Insufficient balance"
```bash
# Forking requires gas fees
# Get testnet tokens: https://faucet.sui.io/
```

### Royalty Not Paid

**Issue**: Upstream author not receiving royalties

**Check**:
```bash
# 1. Verify repository is actually a fork
provenance certificate --repo <REPO_ID>

# 2. Check if repository has price > 0
# Royalties only paid on purchases, not free repos

# 3. Query royalty events
# Use Sui Explorer to view RoyaltyPaid events
```

## Related Documentation

- [Repository Management](./repositories.md)
- [Marketplace](./marketplace.md)
- [Smart Contracts](../architecture/smart-contracts.md)
- [CLI: fork command](../cli/fork.md)
