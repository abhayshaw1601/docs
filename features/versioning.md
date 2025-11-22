# Model Versioning & DAG Structure

## Overview

AI Provenance Pro implements a Git-like Directed Acyclic Graph (DAG) structure for version control, enabling complex branching, merging, and dependency tracking for AI models.

## Version Structure

### VersionNode

```move
struct VersionNode {
    root_blob_id: String,              // Primary Walrus blob ID
    parents: vector<ID>,               // Parent version IDs (DAG)
    author: address,                   // Commit author
    timestamp: u64,                    // Creation time
    message: String,                   // Commit message
    version_id: ID,                    // Unique identifier
    metrics: VecMap<String, String>,   // AI performance metrics
    model_shards: vector<String>,      // Multiple Walrus blob IDs
    dependencies: vector<ID>,          // External repository dependencies
    shard_count: u64,                  // Number of shards
    total_size_bytes: u64              // Total model size
}
```

## Committing Versions

### Basic Commit

```bash
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --branch main \
  --message "Initial model release" \
  --file model.bin \
  --accuracy 98.5 \
  --loss 0.02 \
  --epochs 100 \
  --f1-score 0.92
```

### With Dependencies

```bash
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --branch main \
  --message "Fine-tuned on medical data" \
  --file model.bin \
  --deps 0x123...,0x456...  # Dependency repository IDs
  --accuracy 99.2
```

### Commit Flow

```
Developer
    │
    ├─> 1. Shard model file (100MB chunks)
    │       └─> Upload to Walrus
    │           └─> Get blob IDs
    │
    ├─> 2. Create version transaction
    │       ├─> Store blob IDs
    │       ├─> Store metrics
    │       ├─> Link to parents
    │       └─> Update branch pointer
    │
    └─> 3. Emit NewCommit event
```

## Branching

### Create Branch

```bash
provenance create-branch \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --name feature-dropout \
  --version <VERSION_ID>
```

### Branch Strategy

```
main (production)
    │
    ├─> v1.0 ─> v1.1 ─> v1.2
    │
    └─> dev (development)
            │
            ├─> experimental-1
            └─> experimental-2
```

### Common Patterns

**GitFlow Style:**
```bash
# Main branch: stable releases
provenance commit --branch main --file stable-v1.0.bin

# Dev branch: integration
provenance commit --branch dev --file dev-build.bin

# Feature branches
provenance commit --branch feature-attention --file attention.bin
provenance commit --branch feature-dropout --file dropout.bin
```

## DAG Structure

### Linear History

```
v1 ─> v2 ─> v3 ─> v4
```

Each version has one parent.

### Branching

```
        ┌─> v3 (feature-a)
        │
v1 ─> v2
        │
        └─> v4 (feature-b)
```

Versions diverge from common ancestor.

### Merging (Future)

```
        ┌─> v3 ─┐
        │       │
v1 ─> v2        ├─> v5 (merge)
        │       │
        └─> v4 ─┘
```

Version with multiple parents.

## Version History

### View Log

```bash
provenance log --repo-id <REPO_ID>
```

**Output:**
```
╔════════════════════════════════════════════════════════╗
║              REPOSITORY VERSION HISTORY                ║
╚════════════════════════════════════════════════════════╝

Version: 0x50d5c56bd7e011...
Author: 0xaedc8923f06ab9e...
Date: 2024-01-15 10:30:45
Branch: main
Message: Improved accuracy with dropout layers

Metrics:
  Accuracy: 98.5%
  Loss: 0.02
  Epochs: 100
  F1-Score: 0.92

Shards: 3 (Total: 1.2 GB)
Dependencies: 2 repositories

─────────────────────────────────────────────────────────

Version: 0x9zq3jsmL...
Author: 0xaedc8923f06ab9e...
Date: 2024-01-10 14:20:30
Branch: main
Message: Initial release

Metrics:
  Accuracy: 95.0%
  Loss: 0.05
  Epochs: 50

Shards: 2 (Total: 800 MB)
Dependencies: None
```

### Query Specific Version

```typescript
const version = await client.getObject({
  id: versionId,
  options: { showContent: true }
});

const fields = (version.data.content as any).fields;

console.log('Author:', fields.author);
console.log('Message:', fields.message);
console.log('Timestamp:', new Date(fields.timestamp * 1000));
console.log('Shards:', fields.model_shards);
console.log('Metrics:', fields.metrics);
```

## Model Sharding

### Automatic Sharding

Models are automatically split into chunks:

```
Large Model (5 GB)
    │
    ├─> Shard 1: 100 MB → Walrus Blob ID: abc123...
    ├─> Shard 2: 100 MB → Walrus Blob ID: def456...
    ├─> Shard 3: 100 MB → Walrus Blob ID: ghi789...
    ├─> ...
    └─> Shard 50: 100 MB → Walrus Blob ID: xyz999...
```

### Shard Configuration

```json
{
  "default_shard_size": 104857600,  // 100 MB
  "max_concurrent_uploads": 5
}
```

### Shard Information

```bash
provenance certificate --repo <REPO_ID>
```

Shows shard details:
```
📦 Model Storage Information:

   Latest Commit:
     Version ID: 0x50d5c56bd7e011...
     Root Blob: KmknKnab1U9C2I_XsAs5OVotrvbQC1...
     Branch: main
     Message: Improved accuracy

   💡 Model shards stored on Walrus
      walrus read KmknKnab1U9C2I_XsAs5OVotrvbQC1...
```

## Metrics Tracking

### Supported Metrics

```bash
provenance commit \
  --accuracy 98.5 \
  --loss 0.02 \
  --epochs 100 \
  --f1-score 0.92
```

### Custom Metrics

Store any key-value pairs:

```typescript
const metrics = {
  "Accuracy": "98.5",
  "Loss": "0.02",
  "Precision": "0.95",
  "Recall": "0.93",
  "AUC": "0.99",
  "Training-Time": "24h",
  "Dataset-Size": "10M"
};
```

### Metrics Evolution

Track improvements over time:

```
v1.0: Accuracy 95.0%, Loss 0.05
v1.1: Accuracy 96.5%, Loss 0.03  (+1.5% accuracy)
v1.2: Accuracy 98.5%, Loss 0.02  (+2.0% accuracy)
```

## Dependencies

### Declare Dependencies

```bash
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --file model.bin \
  --deps <DATASET_REPO_ID>,<BASE_MODEL_REPO_ID>
```

### Dependency Graph

```
Medical-AI-Model
    │
    ├─> depends on: Medical-Dataset
    │                   └─> depends on: Raw-Medical-Data
    │
    └─> depends on: GPT-Base-Model
                        └─> depends on: Tokenizer
```

### Query Dependencies

```bash
provenance inspect --repo <REPO_ID> --max-depth 5
```

**Output:**
```
📊 DEPENDENCY ANALYSIS

Repository: Medical-AI-Model
├─> Medical-Dataset (0x123...)
│   └─> Raw-Medical-Data (0x456...)
└─> GPT-Base-Model (0x789...)
    └─> Tokenizer (0xabc...)

Total Repositories: 5
Dependency Depth: 3
```

## Version Events

### NewCommit Event

```move
public struct NewCommit has copy, drop {
    repo_id: ID,
    version_id: ID,
    root_blob_id: String,
    branch_name: String,
    author: address,
}
```

### Query Commits

```typescript
const events = await client.queryEvents({
  query: {
    MoveEventType: `${packageId}::version_fs::NewCommit`
  },
  limit: 100
});

events.data.forEach(event => {
  const data = event.parsedJson;
  console.log('Version:', data.version_id);
  console.log('Branch:', data.branch_name);
  console.log('Author:', data.author);
});
```

## Best Practices

### Commit Messages

```bash
# Good
provenance commit --message "Added dropout layers, improved accuracy by 3%"
provenance commit --message "Fine-tuned on medical dataset, 10M samples"
provenance commit --message "Quantized to int8, reduced size by 75%"

# Bad
provenance commit --message "update"
provenance commit --message "fix"
provenance commit --message "v2"
```

### Branching Strategy

```bash
# Production: main branch only
provenance commit --branch main --file production-v1.0.bin

# Development: use dev branch
provenance commit --branch dev --file experimental.bin

# Features: separate branches
provenance commit --branch feature-attention --file attention.bin
```

### Metrics Documentation

```bash
# Include all relevant metrics
provenance commit \
  --accuracy 98.5 \
  --loss 0.02 \
  --epochs 100 \
  --f1-score 0.92 \
  --message "Metrics: Precision=0.95, Recall=0.93, AUC=0.99"
```

## Advanced Topics

### Version Comparison

```typescript
async function compareVersions(v1Id: string, v2Id: string) {
  const v1 = await getVersion(v1Id);
  const v2 = await getVersion(v2Id);
  
  const metrics1 = v1.metrics;
  const metrics2 = v2.metrics;
  
  console.log('Accuracy:', metrics1.Accuracy, '→', metrics2.Accuracy);
  console.log('Loss:', metrics1.Loss, '→', metrics2.Loss);
  console.log('Size:', v1.total_size_bytes, '→', v2.total_size_bytes);
}
```

### Automated Versioning

```bash
#!/bin/bash
# auto-commit.sh

VERSION=$(date +%Y%m%d-%H%M%S)
MESSAGE="Automated commit: $VERSION"

provenance commit \
  --repo $REPO_ID \
  --cap $CAP_ID \
  --branch main \
  --file model.bin \
  --message "$MESSAGE" \
  --accuracy $(cat metrics/accuracy.txt) \
  --loss $(cat metrics/loss.txt)
```

### CI/CD Integration

```yaml
# .github/workflows/commit.yml
name: Auto Commit Model
on:
  push:
    paths:
      - 'models/**'

jobs:
  commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: |
          npm run cli -- commit \
            --repo ${{ secrets.REPO_ID }} \
            --cap ${{ secrets.CAP_ID }} \
            --branch main \
            --file models/latest.bin \
            --message "CI/CD: ${{ github.sha }}"
```

## Related Documentation

- [Repository Management](./repositories.md)
- [Model Sharding](../architecture/storage.md)
- [Dependency Tracking](./dependencies.md)
- [CLI: commit command](../cli/commit.md)
