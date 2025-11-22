# CLI Command Reference

## Overview

The AI Provenance Pro CLI (`provenance`) provides a comprehensive command-line interface for managing AI model provenance, verification, and monetization on the Sui blockchain.

## Installation

```bash
npm install -g ai-provenance-cli
```

Or use locally:
```bash
npm install
npm run build
npm run cli -- <command>
```

## Global Options

All commands support these global options:

| Option | Description | Default |
|--------|-------------|---------|
| `-V, --version` | Output version number | - |
| `-c, --config <path>` | Configuration file path | `~/.provenance/config.json` |
| `-h, --help` | Display help | - |

## Environment Variables

Required environment variables:

```bash
# Sui private key (required for all write operations)
export SUI_PRIVATE_KEY="suiprivkey1..."

# Package ID (auto-detected from deployment-info.json)
export PACKAGE_ID="0x..."
```

## Command Categories

### Repository Management
- [`create-repository`](./create-repository.md) - Create new AI model repository
- [`fork`](./fork.md) - Fork existing repository with attribution

### Version Control
- [`commit`](./commit.md) - Commit model version with metrics
- [`log`](./log.md) - Display version history
- [`pull`](./pull.md) - Download model from repository

### Verification & Compliance
- [`verify`](./verify.md) - Execute TEE verification
- [`certificate`](./certificate.md) - Generate provenance certificate
- [`audit-report`](./audit-report.md) - Generate compliance audit report

### Discovery & Analysis
- [`storefront`](./storefront.md) - Browse marketplace
- [`inspect`](./inspect.md) - Analyze dependencies

## Quick Start Examples

### Create and Commit a Model

```bash
# 1. Create repository
provenance create-repository \
  --name "MyAIModel" \
  --price 0

# Save the REPO_ID and CAP_ID from output

# 2. Commit model with metrics
provenance commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --branch main \
  --message "Initial release" \
  --file ./model.bin \
  --accuracy 98.5 \
  --loss 0.02 \
  --epochs 100 \
  --f1-score 0.92
```

### Verify and Generate Certificate

```bash
# 3. Verify model authenticity
provenance verify --repo <REPO_ID>

# 4. Generate provenance certificate
provenance certificate --repo <REPO_ID>
```

### Fork and Monetize

```bash
# 5. Fork repository (as different user)
provenance fork \
  --from <ORIGINAL_REPO_ID> \
  --name "MyForkedModel" \
  --price 1000000000  # 1 SUI in MIST

# 6. Browse marketplace
provenance storefront
```

## Command Output

All commands provide:

### Success Output
- ✅ Green checkmarks for successful operations
- 📦 Relevant IDs (Repository, Transaction, Blob)
- 📊 Metrics and statistics
- 🔗 Explorer links

### Error Output
- ❌ Red error messages
- 💡 Helpful suggestions
- 🔍 Debugging information

### Progress Indicators
- ⏳ Spinners for long operations
- 📊 Progress bars for uploads
- 🔄 Status updates

## Configuration File

Default location: `~/.provenance/config.json`

```json
{
  "sui_rpc": "https://fullnode.testnet.sui.io:443",
  "walrus_api": "https://publisher.walrus-testnet.walrus.space",
  "default_shard_size": 104857600,
  "max_concurrent_uploads": 5,
  "wallet_address": "0x..."
}
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | Network error |
| 4 | Insufficient balance |
| 5 | Permission denied |

## Debugging

Enable verbose output:

```bash
# Set debug environment variable
export DEBUG=provenance:*

# Run command
provenance <command>
```

View transaction details:

```bash
# All commands output transaction digests
# View on Sui Explorer:
https://suiexplorer.com/txblock/<DIGEST>?network=testnet
```

## Best Practices

### 1. Repository Naming
- Use descriptive names: `GPT-4-Fine-Tuned-Medical`
- Include version info: `BERT-v2.0-Quantized`
- Avoid special characters

### 2. Commit Messages
- Be descriptive: "Added dropout layers for better generalization"
- Include metrics: "Improved accuracy from 95% to 98%"
- Reference issues: "Fixes overfitting issue #123"

### 3. Metrics
- Always include key metrics (accuracy, loss)
- Use consistent formats: "98.5" not "98.5%"
- Document metric definitions in README

### 4. Pricing
- Price in MIST (1 SUI = 1,000,000,000 MIST)
- Consider market rates
- Use 0 for free/open-source models

### 5. Security
- Never commit private keys to git
- Use environment variables for credentials
- Rotate keys regularly
- Keep RepoCap objects secure

## Common Workflows

### Development Workflow

```bash
# 1. Create dev repository
provenance create-repository --name "MyModel-Dev" --price 0

# 2. Iterative commits
provenance commit --repo <ID> --cap <CAP> --branch dev --file model-v1.bin
provenance commit --repo <ID> --cap <CAP> --branch dev --file model-v2.bin

# 3. Verify before production
provenance verify --repo <ID>

# 4. Create production fork
provenance fork --from <DEV_ID> --name "MyModel-Prod" --price 1000000000
```

### Compliance Workflow

```bash
# 1. Commit model with full metrics
provenance commit \
  --repo <ID> \
  --cap <CAP> \
  --file model.bin \
  --accuracy 98.5 \
  --loss 0.02 \
  --epochs 100 \
  --f1-score 0.92

# 2. Run multiple verifications
for i in {1..10}; do
  provenance verify --repo <ID>
done

# 3. Generate audit report
provenance audit-report --repo <ID> --out ./audit.html

# 4. Generate certificate
provenance certificate --repo <ID> > certificate.json
```

### Marketplace Workflow

```bash
# 1. Browse available models
provenance storefront

# 2. Inspect model details
provenance inspect --repo <ID>

# 3. Check version history
provenance log --repo-id <ID>

# 4. Download model
provenance pull --repo <ID> --output ./downloaded-model
```

## Troubleshooting

### Command Not Found

```bash
# Ensure CLI is built
npm run build

# Use full path
npm run cli -- <command>

# Or install globally
npm install -g .
```

### Insufficient Gas

```bash
# Check balance
sui client gas

# Get testnet tokens
# Visit: https://faucet.sui.io/
```

### Transaction Failed

```bash
# Check transaction on explorer
# Look for error message in effects
# Verify all required arguments provided
# Ensure wallet has sufficient balance
```

### Slow Upload

```bash
# Reduce shard size in config
# Increase max_concurrent_uploads
# Check network connection
# Try different Walrus endpoint
```

## Next Steps

- [Create Your First Repository](../guides/first-repository.md)
- [Understanding Verification](../guides/verification.md)
- [Monetization Guide](../guides/monetization.md)
- [API Reference](../api/typescript-sdk.md)
