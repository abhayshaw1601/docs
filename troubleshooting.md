# Troubleshooting Guide

## Common Issues & Solutions

### Installation Issues

#### Command Not Found

**Problem**: `provenance: command not found`

**Solutions**:
```bash
# Option 1: Use npm run cli
npm run cli -- <command>

# Option 2: Add to PATH
export PATH=$PATH:./node_modules/.bin

# Option 3: Install globally
npm install -g .
provenance <command>

# Option 4: Use npx
npx provenance <command>
```

#### Module Not Found

**Problem**: `Cannot find module '@mysten/sui'`

**Solutions**:
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install

# Verify Node version
node --version  # Should be v18+

# Check package.json
cat package.json | grep "@mysten/sui"
```

#### Build Errors

**Problem**: TypeScript compilation fails

**Solutions**:
```bash
# Clean build
rm -rf dist
npm run build

# Check TypeScript version
npx tsc --version

# Install dev dependencies
npm install --save-dev typescript ts-node

# Check for syntax errors
npx tsc --noEmit
```

### Configuration Issues

#### Environment Variables Not Set

**Problem**: `SUI_PRIVATE_KEY env var not set`

**Solutions**:
```bash
# Set in current session
export SUI_PRIVATE_KEY="suiprivkey1..."

# Add to .env file
echo "SUI_PRIVATE_KEY=suiprivkey1..." >> .env

# Verify
echo $SUI_PRIVATE_KEY

# For PowerShell (Windows)
$env:SUI_PRIVATE_KEY="suiprivkey1..."
```

#### Config File Not Found

**Problem**: Cannot load configuration

**Solutions**:
```bash
# Create config directory
mkdir -p ~/.provenance

# Generate default config
npm run cli -- --help  # Auto-creates config

# Specify custom config
npm run cli -- --config ./my-config.json <command>

# Check config location
ls -la ~/.provenance/config.json
```

#### Invalid Package ID

**Problem**: `packageId missing in deployment-info.json`

**Solutions**:
```bash
# Check deployment info
cat deployment-info.json

# Set environment variable
export PACKAGE_ID="0x7bb1869916ab70453bb935830d664cba9ea46889e69d42e20bfe025714da0bf8"

# Update deployment-info.json
echo '{"packageId":"0x..."}' > deployment-info.json
```

### Blockchain Issues

#### Insufficient Balance

**Problem**: `Insufficient balance for transaction`

**Solutions**:
```bash
# Check balance
sui client gas

# Get testnet tokens
# Visit: https://faucet.sui.io/
# Enter your wallet address

# Verify address
sui client active-address

# Check transaction cost
# Most operations: 0.01-0.1 SUI
```

#### Transaction Failed

**Problem**: Transaction rejected by blockchain

**Solutions**:
```bash
# Check transaction on explorer
# https://suiexplorer.com/txblock/<DIGEST>?network=testnet

# Common errors:
# 1. Insufficient gas
sui client gas

# 2. Invalid object ID
npm run cli -- storefront  # List valid repos

# 3. Permission denied
# Ensure you own the RepoCap

# 4. Network issues
ping fullnode.testnet.sui.io

# Try alternative RPC
export SUI_RPC_URL="https://sui-testnet.nodeinfra.com"
```

#### Network Timeout

**Problem**: `Timeout waiting for transaction`

**Solutions**:
```bash
# Increase timeout (in code)
# Default: 30 seconds

# Check network
ping fullnode.testnet.sui.io
ping publisher.walrus-testnet.walrus.space

# Try different RPC endpoint
export SUI_RPC_URL="https://fullnode.testnet.sui.io:443"

# Check firewall
# Ensure ports 443 and 9000 are open
```

### Command-Specific Issues

#### Create Repository Failed

**Problem**: Cannot create repository

**Checklist**:
```bash
# 1. Check balance
sui client gas

# 2. Verify private key
echo $SUI_PRIVATE_KEY

# 3. Test connection
npm run cli -- storefront

# 4. Check package ID
echo $PACKAGE_ID

# 5. Try with minimal options
npm run cli -- create-repository --name "Test" --price 0
```

#### Commit Failed

**Problem**: Cannot commit model

**Solutions**:
```bash
# 1. Verify repository exists
npm run cli -- certificate --repo <REPO_ID>

# 2. Check file exists
ls -lh model.bin

# 3. Verify you have RepoCap
# Check wallet for RepoCap NFT

# 4. Test with small file
echo "test" > test.bin
npm run cli -- commit --repo <ID> --cap <CAP> --file test.bin

# 5. Check Walrus connection
curl https://publisher.walrus-testnet.walrus.space/v1/blobs
```

#### Verify Failed

**Problem**: Verification fails

**Solutions**:
```bash
# 1. Ensure repository has commits
npm run cli -- log --repo-id <REPO_ID>

# 2. Check main branch exists
npm run cli -- certificate --repo <REPO_ID>

# 3. Verify repository ID is correct
npm run cli -- storefront

# 4. Try with specific version
npm run cli -- verify --repo <REPO_ID> --version <VERSION_ID>

# 5. Check transaction status
# View on Sui Explorer
```

#### Fork Failed

**Problem**: Cannot fork repository

**Solutions**:
```bash
# 1. Verify original repository exists
npm run cli -- certificate --repo <ORIGINAL_ID>

# 2. Check balance for gas
sui client gas

# 3. Ensure unique name
npm run cli -- fork --from <ID> --name "UniqueNameHere" --price 0

# 4. Verify package ID
echo $PACKAGE_ID
```

#### Pull Failed

**Problem**: Cannot download model

**Solutions**:
```bash
# 1. Verify repository and version exist
npm run cli -- log --repo-id <REPO_ID>

# 2. Check output directory permissions
mkdir -p ./output
chmod 755 ./output

# 3. Ensure sufficient disk space
df -h

# 4. Check Walrus connection
curl https://aggregator.walrus-testnet.walrus.space/v1/blobs/<BLOB_ID>

# 5. Try with different output path
npm run cli -- pull --repo <ID> --output /tmp/model
```

### Storage Issues

#### Walrus Upload Failed

**Problem**: Cannot upload to Walrus

**Solutions**:
```bash
# 1. Check Walrus endpoint
curl https://publisher.walrus-testnet.walrus.space

# 2. Verify file size
ls -lh model.bin

# 3. Check network connectivity
ping publisher.walrus-testnet.walrus.space

# 4. Try smaller file
head -c 1M model.bin > small-model.bin
npm run cli -- commit --file small-model.bin

# 5. Increase timeout in config
# Edit ~/.provenance/config.json
# Add: "upload_timeout": 300000
```

#### Shard Upload Timeout

**Problem**: Shard upload takes too long

**Solutions**:
```bash
# 1. Reduce shard size
# Edit config.json:
{
  "default_shard_size": 52428800  // 50MB instead of 100MB
}

# 2. Reduce concurrent uploads
{
  "max_concurrent_uploads": 3  // Instead of 5
}

# 3. Check network speed
speedtest-cli

# 4. Use wired connection instead of WiFi

# 5. Try during off-peak hours
```

### Permission Issues

#### Access Denied

**Problem**: `ENotOwner` or permission denied

**Solutions**:
```bash
# 1. Verify you own the repository
npm run cli -- certificate --repo <REPO_ID>
# Check if "Owner Address" matches your address

# 2. Check your address
sui client active-address

# 3. Verify you have RepoCap
# RepoCap is required for write operations

# 4. Ensure correct private key
echo $SUI_PRIVATE_KEY

# 5. For forked repos, you need the fork's RepoCap
# Not the original's RepoCap
```

#### Cannot Transfer RepoCap

**Problem**: RepoCap transfer failed

**Solutions**:
```bash
# 1. Verify you own the RepoCap
sui client objects

# 2. Check recipient address is valid
# Must be valid Sui address starting with 0x

# 3. Ensure sufficient gas
sui client gas

# 4. Use Sui CLI for transfer
sui client transfer \
  --to <RECIPIENT_ADDRESS> \
  --object-id <REPCAP_ID> \
  --gas-budget 10000000
```

### Performance Issues

#### Slow Uploads

**Problem**: Model upload is very slow

**Solutions**:
```bash
# 1. Check network speed
speedtest-cli

# 2. Reduce shard size
# Edit ~/.provenance/config.json
"default_shard_size": 52428800  # 50MB

# 3. Increase concurrent uploads
"max_concurrent_uploads": 10

# 4. Compress model before upload
gzip model.bin
npm run cli -- commit --file model.bin.gz

# 5. Use faster network connection
```

#### Slow Verification

**Problem**: Verification takes too long

**Solutions**:
```bash
# 1. This is normal - each verification is a blockchain transaction
# Typical time: 3-5 seconds per verification

# 2. Run verifications in parallel (not recommended)
# Can cause nonce issues

# 3. Use batch verification script
for i in {1..10}; do
  npm run cli -- verify --repo <ID> &
  sleep 1
done
wait

# 4. Check RPC endpoint performance
# Try different endpoint if slow
```

### Data Issues

#### Repository Not Found

**Problem**: `Repository <ID> not found`

**Solutions**:
```bash
# 1. Verify repository ID
npm run cli -- storefront

# 2. Check on Sui Explorer
# https://suiexplorer.com/object/<REPO_ID>?network=testnet

# 3. Ensure using correct network (testnet vs mainnet)
echo $SUI_RPC_URL

# 4. Repository might be on different network
# Check deployment-info.json for network

# 5. Try with full object ID (with 0x prefix)
```

#### Version Not Found

**Problem**: Cannot find specific version

**Solutions**:
```bash
# 1. List all versions
npm run cli -- log --repo-id <REPO_ID>

# 2. Check branch exists
npm run cli -- certificate --repo <REPO_ID>

# 3. Verify version ID format
# Should be 32-byte hex with 0x prefix

# 4. Query events for version
# Use Sui Explorer to find version IDs
```

#### Metrics Not Showing

**Problem**: Metrics not displayed

**Solutions**:
```bash
# 1. Verify metrics were included in commit
npm run cli -- log --repo-id <REPO_ID>

# 2. Check metric format
# Should be: --accuracy 98.5 (not --accuracy "98.5%")

# 3. Query version directly
# Use Sui Explorer to view version object

# 4. Metrics are optional
# Commit succeeds even without metrics
```

### Integration Issues

#### CI/CD Pipeline Fails

**Problem**: Automated commits fail in CI/CD

**Solutions**:
```yaml
# 1. Set environment variables in CI
env:
  SUI_PRIVATE_KEY: ${{ secrets.SUI_PRIVATE_KEY }}
  PACKAGE_ID: ${{ secrets.PACKAGE_ID }}

# 2. Install dependencies
- run: npm install

# 3. Build project
- run: npm run build

# 4. Test connection first
- run: npm run cli -- storefront

# 5. Use absolute paths
- run: npm run cli -- commit --file $PWD/model.bin
```

#### Docker Container Issues

**Problem**: CLI doesn't work in Docker

**Solutions**:
```dockerfile
# 1. Use correct Node version
FROM node:18

# 2. Install dependencies
RUN npm install

# 3. Build project
RUN npm run build

# 4. Set environment variables
ENV SUI_PRIVATE_KEY=suiprivkey1...
ENV PACKAGE_ID=0x...

# 5. Use CMD not ENTRYPOINT
CMD ["npm", "run", "cli", "--", "storefront"]
```

## Debugging Tips

### Enable Debug Logging

```bash
# Set debug environment variable
export DEBUG=provenance:*

# Run command
npm run cli -- <command>

# View detailed logs
```

### Check Transaction Details

```bash
# 1. Get transaction digest from command output
# Example: 8E9rncCUa6n5zRQ139xUnSoYKbP64Nu7...

# 2. View on Sui Explorer
# https://suiexplorer.com/txblock/<DIGEST>?network=testnet

# 3. Check transaction status
sui client tx <DIGEST>

# 4. View events
# Events tab in Sui Explorer
```

### Verify Object State

```bash
# 1. Query object
sui client object <OBJECT_ID>

# 2. Check object type
# Should be: version_fs::Repository or version_fs::RepoCap

# 3. View object on explorer
# https://suiexplorer.com/object/<OBJECT_ID>?network=testnet

# 4. Check object owner
# Ensure you own the object
```

### Test Network Connectivity

```bash
# Test Sui RPC
curl https://fullnode.testnet.sui.io:443

# Test Walrus Publisher
curl https://publisher.walrus-testnet.walrus.space

# Test Walrus Aggregator
curl https://aggregator.walrus-testnet.walrus.space

# Check DNS resolution
nslookup fullnode.testnet.sui.io

# Test with different network
ping 8.8.8.8
```

## Getting Help

### Before Asking for Help

1. **Check this troubleshooting guide**
2. **Search existing issues**: [GitHub Issues](https://github.com/abhayshaw1601/move/issues)
3. **Check documentation**: [Full Docs](./README.md)
4. **Verify your setup**: Run `npm run cli -- --version`

### When Reporting Issues

Include:
```bash
# 1. Version information
npm run cli -- --version
node --version
npm --version

# 2. Command that failed
npm run cli -- <command>

# 3. Full error message
# Copy entire error output

# 4. Environment
echo $SUI_PRIVATE_KEY | head -c 20  # First 20 chars only
echo $PACKAGE_ID
echo $SUI_RPC_URL

# 5. Transaction digest (if applicable)
# From command output

# 6. Steps to reproduce
# Exact commands you ran
```

### Support Channels

- **GitHub Issues**: [Report bugs](https://github.com/abhayshaw1601/move/issues)
- **GitHub Discussions**: [Ask questions](https://github.com/abhayshaw1601/move/discussions)
- **Documentation**: [Read docs](./README.md)
- **Email**: support@aiprovenancepro.com

## Quick Fixes

### Reset Everything

```bash
# 1. Clean install
rm -rf node_modules package-lock.json dist
npm install
npm run build

# 2. Reset configuration
rm -rf ~/.provenance
npm run cli -- --help  # Regenerates config

# 3. Verify environment
export SUI_PRIVATE_KEY="suiprivkey1..."
export PACKAGE_ID="0x..."

# 4. Test basic command
npm run cli -- storefront
```

### Emergency Recovery

```bash
# If nothing works:

# 1. Clone fresh copy
cd ..
git clone https://github.com/abhayshaw1601/move.git move-fresh
cd move-fresh

# 2. Install
npm install

# 3. Build
npm run build

# 4. Copy .env
cp ../move/.env .

# 5. Test
npm run cli -- storefront
```

## Related Documentation

- [Installation Guide](./installation.md)
- [Configuration Guide](./configuration.md)
- [CLI Reference](./cli/overview.md)
- [Architecture](./architecture/overview.md)
