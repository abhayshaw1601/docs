# Quick Start Guide

## 5-Minute Setup

This guide will get you up and running with AI Provenance Pro in 5 minutes.

## Step 1: Install (1 minute)

```bash
# Clone repository
git clone https://github.com/abhayshaw1601/move.git
cd move

# Install and build
npm install
npm run build
```

## Step 2: Configure (1 minute)

```bash
# Set your Sui private key
export SUI_PRIVATE_KEY="suiprivkey1..."

# Verify configuration
npm run cli -- --help
```

## Step 3: Create Repository (1 minute)

```bash
# Create your first AI model repository
npm run cli -- create-repository \
  --name "MyFirstModel" \
  --price 0

# Save the REPO_ID and CAP_ID from output
```

**Example Output:**
```
✅ Repository created

Repository ID: 0xed328706518ac9968a5342b4baa53f6b9d201a1942af46af38d3b1acaa632279
Capability ID: 0xb3c2b63a6b7a96b72858edeb001e79b5a145f1d13157897a959dd122aded26a1
```

## Step 4: Commit Model (1 minute)

```bash
# Create a test model file
echo "My AI Model Data" > model.bin

# Commit to blockchain
npm run cli -- commit \
  --repo <REPO_ID> \
  --cap <CAP_ID> \
  --branch main \
  --message "Initial commit" \
  --file model.bin \
  --accuracy 95.5 \
  --loss 0.05
```

## Step 5: Verify & Certificate (1 minute)

```bash
# Verify model authenticity
npm run cli -- verify --repo <REPO_ID>

# Generate provenance certificate
npm run cli -- certificate --repo <REPO_ID>
```

## 🎉 Congratulations!

You've successfully:
- ✅ Created an AI model repository on Sui blockchain
- ✅ Committed a model with metrics to Walrus storage
- ✅ Verified model authenticity with TEE verification
- ✅ Generated a cryptographic provenance certificate

## What's Next?

### Explore More Features

```bash
# Browse marketplace
npm run cli -- storefront

# View version history
npm run cli -- log --repo-id <REPO_ID>

# Fork a repository
npm run cli -- fork --from <REPO_ID> --name "MyFork" --price 0

# Generate audit report
npm run cli -- audit-report --repo <REPO_ID> --out audit.html
```

### Learn Core Concepts

- [Repository Management](./features/repositories.md)
- [Model Versioning](./features/versioning.md)
- [TEE Verification](./features/verification.md)
- [Fork & Royalties](./features/fork-royalties.md)

### Build Your Workflow

- [Development Workflow](./guides/first-repository.md)
- [Compliance Workflow](./compliance/eu-ai-act.md)
- [Monetization Guide](./guides/monetization.md)

## Common Next Steps

### For Developers

```bash
# Set up continuous verification
# Add to your CI/CD pipeline
npm run cli -- verify --repo <REPO_ID>

# Automate commits
npm run cli -- commit --repo <REPO_ID> --cap <CAP_ID> --file latest-model.bin
```

### For Model Creators

```bash
# Build trust score
for i in {1..50}; do
  npm run cli -- verify --repo <REPO_ID>
done

# Set pricing
npm run cli -- fork --from <REPO_ID> --name "Premium-Model" --price 1000000000
```

### For Compliance Officers

```bash
# Generate compliance report
npm run cli -- audit-report --repo <REPO_ID> --out compliance-report.html

# Export certificate
npm run cli -- certificate --repo <REPO_ID> > certificate.json
```

## Troubleshooting

### Issue: "SUI_PRIVATE_KEY not set"

```bash
# Set environment variable
export SUI_PRIVATE_KEY="your_key_here"

# Or add to .env file
echo "SUI_PRIVATE_KEY=your_key_here" > .env
```

### Issue: "Insufficient balance"

```bash
# Get testnet tokens
# Visit: https://faucet.sui.io/
# Enter your wallet address
```

### Issue: "Repository not found"

```bash
# Verify repository ID
npm run cli -- storefront

# Check transaction on explorer
# https://suiexplorer.com/object/<REPO_ID>?network=testnet
```

## Example Workflows

### Complete Development Cycle

```bash
# 1. Create dev repository
npm run cli -- create-repository --name "Model-Dev" --price 0

# 2. Iterative development
npm run cli -- commit --repo <ID> --cap <CAP> --file model-v1.bin
npm run cli -- commit --repo <ID> --cap <CAP> --file model-v2.bin
npm run cli -- commit --repo <ID> --cap <CAP> --file model-v3.bin

# 3. Verify before release
npm run cli -- verify --repo <ID>

# 4. Create production release
npm run cli -- fork --from <ID> --name "Model-Prod" --price 1000000000

# 5. Generate documentation
npm run cli -- certificate --repo <ID> > README-certificate.json
npm run cli -- audit-report --repo <ID> --out audit.html
```

### Marketplace Seller

```bash
# 1. Create premium model
npm run cli -- create-repository --name "Premium-GPT" --price 5000000000

# 2. Commit with full metrics
npm run cli -- commit \
  --repo <ID> \
  --cap <CAP> \
  --file model.bin \
  --accuracy 98.5 \
  --loss 0.02 \
  --epochs 100 \
  --f1-score 0.92

# 3. Build trust (run 100 verifications)
for i in {1..100}; do npm run cli -- verify --repo <ID>; done

# 4. List on marketplace
npm run cli -- storefront
```

## Resources

- **Documentation**: [Full Docs](./README.md)
- **CLI Reference**: [Commands](./cli/overview.md)
- **Examples**: [GitHub Examples](https://github.com/abhayshaw1601/move/tree/main/examples)
- **Support**: [Issues](https://github.com/abhayshaw1601/move/issues)

## Get Help

- 📖 [Full Documentation](./README.md)
- 💬 [GitHub Discussions](https://github.com/abhayshaw1601/move/discussions)
- 🐛 [Report Issues](https://github.com/abhayshaw1601/move/issues)
- 📧 [Contact Support](mailto:support@aiprovenancepro.com)
