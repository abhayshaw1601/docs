# Installation Guide

## Prerequisites

### Required Software

- **Node.js**: v18.0.0 or higher
- **npm**: v8.0.0 or higher
- **Git**: Latest version

### System Requirements

- **OS**: Windows, macOS, or Linux
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 1GB free space
- **Network**: Stable internet connection

## Installation Methods

### Method 1: NPM Package (Recommended)

```bash
# Install globally
npm install -g ai-provenance-cli

# Verify installation
provenance --version
```

### Method 2: From Source

```bash
# Clone repository
git clone https://github.com/abhayshaw1601/move.git
cd move

# Install dependencies
npm install

# Build project
npm run build

# Run CLI
npm run cli -- --help
```

### Method 3: Local Development

```bash
# Clone and setup
git clone https://github.com/abhayshaw1601/move.git
cd move
npm install

# Create symlink for global access
npm link

# Use globally
provenance --help
```

## Configuration

### 1. Environment Variables

Create a `.env` file in your project root:

```bash
# Sui Blockchain Configuration
SUI_PRIVATE_KEY=suiprivkey1...
SUI_ADDRESS=0x...
SUI_RPC_URL=https://fullnode.testnet.sui.io:443
PACKAGE_ID=0x7bb1869916ab70453bb935830d664cba9ea46889e69d42e20bfe025714da0bf8

# Walrus Storage Configuration
WALRUS_API_URL=https://publisher.walrus-testnet.walrus.space
```

### 2. Configuration File

The CLI automatically creates `~/.provenance/config.json`:

```json
{
  "sui_rpc": "https://fullnode.testnet.sui.io:443",
  "walrus_api": "https://publisher.walrus-testnet.walrus.space",
  "default_shard_size": 104857600,
  "max_concurrent_uploads": 5,
  "wallet_address": "0x..."
}
```

### 3. Wallet Setup

#### Get Sui Testnet Tokens

1. Visit [Sui Faucet](https://faucet.sui.io/)
2. Enter your wallet address
3. Request testnet SUI tokens
4. Wait for confirmation

#### Generate Wallet (if needed)

```bash
# Install Sui CLI
cargo install --locked --git https://github.com/MystenLabs/sui.git --branch testnet sui

# Create new wallet
sui client new-address ed25519

# Export private key
sui keytool export --key-identity <address>
```

## Verification

### Test Installation

```bash
# Check version
provenance --version

# View help
provenance --help

# Test connection
provenance storefront
```

### Run Health Check

```bash
# Check balance
npm run check-bob

# Test blockchain connection
npm run cli -- storefront
```

## Troubleshooting

### Command Not Found

**Issue**: `provenance: command not found`

**Solution**:
```bash
# Use npm run cli instead
npm run cli -- <command>

# Or add to PATH
export PATH=$PATH:./node_modules/.bin
```

### Module Not Found

**Issue**: `Cannot find module '@mysten/sui'`

**Solution**:
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Build Errors

**Issue**: TypeScript compilation errors

**Solution**:
```bash
# Clean build
rm -rf dist
npm run build

# Check TypeScript version
npx tsc --version
```

### Network Errors

**Issue**: Cannot connect to Sui/Walrus

**Solution**:
```bash
# Check network
ping fullnode.testnet.sui.io

# Try alternative RPC
export SUI_RPC_URL=https://sui-testnet.nodeinfra.com

# Check firewall settings
```

## Platform-Specific Notes

### Windows

```powershell
# Use PowerShell
$env:SUI_PRIVATE_KEY="suiprivkey1..."

# Run commands
npm run cli -- <command>
```

### macOS/Linux

```bash
# Use bash/zsh
export SUI_PRIVATE_KEY="suiprivkey1..."

# Run commands
npm run cli -- <command>
```

## Updating

### Update NPM Package

```bash
npm update -g ai-provenance-cli
```

### Update from Source

```bash
cd move
git pull origin main
npm install
npm run build
```

## Uninstallation

### Remove NPM Package

```bash
npm uninstall -g ai-provenance-cli
```

### Remove Configuration

```bash
# Remove config directory
rm -rf ~/.provenance

# Remove environment variables
unset SUI_PRIVATE_KEY
unset PACKAGE_ID
```

## Next Steps

- [Quick Start Guide](./quickstart.md)
- [Configuration Guide](./configuration.md)
- [CLI Reference](./cli/overview.md)
- [Create Your First Repository](./guides/first-repository.md)
