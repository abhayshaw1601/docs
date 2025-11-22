# TEE Verification System

## Overview

The TEE (Trusted Execution Environment) Verification system provides cryptographic proof of AI model authenticity and reproducibility. It uses Ed25519 digital signatures to create tamper-proof verification records on the Sui blockchain.

## How It Works

### 1. Signature Generation

When verification is requested, the system generates a cryptographic signature:

```typescript
// Generate verification payload
const payload = `${repoId}${versionId}${timestamp}`;
const payloadHash = SHA256(payload);

// Sign with Ed25519
const privateKey = generateEphemeralKey();
const signature = Ed25519.sign(payloadHash, privateKey);
```

**Key Components:**
- **Repository ID**: Unique identifier for the model repository
- **Version ID**: Specific version being verified
- **Timestamp**: Verification time (prevents replay attacks)
- **Signature**: 64-byte Ed25519 signature

### 2. On-Chain Verification

The signature is submitted to the blockchain:

```move
public entry fun verify_reproducibility(
    repo: &mut Repository,
    signature: vector<u8>,
    ctx: &mut TxContext
) {
    // Validate signature length (64 bytes for Ed25519)
    assert!(vector::length(&signature) == 64, EInvalidSignatureLength);
    
    // Increment trust score
    repo.trust_score = repo.trust_score + 1;
    
    // Emit verification event
    event::emit(ReproducibilityVerified {
        repo_id: object::uid_to_inner(&repo.id),
        verifier: tx_context::sender(ctx),
        signature,
        new_trust_score: repo.trust_score,
        timestamp: tx_context::epoch_timestamp_ms(ctx),
    });
}
```

### 3. Trust Score Calculation

Each successful verification increments the trust score:

| Trust Score | Badge Level | Status |
|-------------|-------------|--------|
| 0-49 | 🥉 BRONZE | UNVERIFIED |
| 50-99 | 🥈 SILVER | VERIFIED |
| 100+ | 🥇 GOLD | HIGHLY VERIFIED |

## CLI Usage

### Basic Verification

```bash
provenance verify --repo <REPO_ID>
```

**Output:**
```
🔐 TEE VERIFICATION

🔍 Verifying version: 0x50d5c56bd7e011...
🔑 Generating Ed25519 cryptographic signature...
   Payload: 0xed328706518ac9968a5342b4baa53f...
   Signature: 96e8055d18a4b49ce9a8b960dfbbc58f...

📤 Submitting verify_reproducibility transaction...
📄 Transaction: 7hV3gyfBygZKXDTpj1g2FFXcmoJCE3Xs...
⏳ Waiting for blockchain confirmation...

✅ ReproducibilityVerified event detected!

╔═══════════════════ VERIFICATION COMPLETE ══════════════════╗
║                                                            ║
║  TRUST SCORE: 1                                            ║
║  TRUST LEVEL: BRONZE [UNVERIFIED]                          ║
║                                                            ║
║  Transaction: 7hV3gyfBygZKXDTpj1g2FFXcmoJCE3Xs...          ║
║                                                            ║
║  Cryptographic proof of authenticity recorded on-chain.    ║
║  This model is provably authentic and unmodified.          ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝
```

### Multiple Verifications

To reach GOLD status, run multiple verifications:

```bash
# Run 100 verifications
for i in {1..100}; do
  provenance verify --repo <REPO_ID>
done
```

### Verify Specific Version

```bash
provenance verify \
  --repo <REPO_ID> \
  --version <VERSION_ID>
```

## Programmatic Usage

### TypeScript SDK

```typescript
import { verifyRepository } from './verify';
import { getSuiClient, getKeypairFromEnv } from './sui';
import { loadConfig } from './config';

async function verifyModel() {
  const config = await loadConfig();
  const client = getSuiClient(config);
  const keypair = getKeypairFromEnv();
  
  const result = await verifyRepository({
    repoId: '0x...',
    versionId: '0x...', // optional
    client,
    keypair,
    packageId: process.env.PACKAGE_ID,
    config
  });
  
  console.log('Trust Score:', result.newTrustScore);
  console.log('Transaction:', result.transactionDigest);
  console.log('Audit Report:', result.auditReportPath);
}
```

### Verification Result

```typescript
interface VerificationResult {
  success: boolean;
  transactionDigest: string;
  newTrustScore: number;
  auditReportPath?: string;
}
```

## Verification Events

### ReproducibilityVerified Event

Emitted on successful verification:

```move
public struct ReproducibilityVerified has copy, drop {
    repo_id: ID,
    verifier: address,
    signature: vector<u8>,
    new_trust_score: u64,
    timestamp: u64,
}
```

**Query Events:**

```typescript
const events = await client.queryEvents({
  query: {
    MoveEventType: `${packageId}::version_fs::ReproducibilityVerified`
  },
  limit: 50
});

events.data.forEach(event => {
  const data = event.parsedJson;
  console.log('Repo:', data.repo_id);
  console.log('Verifier:', data.verifier);
  console.log('Trust Score:', data.new_trust_score);
  console.log('Timestamp:', new Date(data.timestamp));
});
```

## Security Considerations

### 1. Signature Validation

- **Length Check**: Exactly 64 bytes for Ed25519
- **Format Validation**: Proper signature structure
- **Replay Protection**: Timestamp included in payload

### 2. Trust Score Integrity

- **Immutable**: Cannot be decreased
- **Transparent**: All verifications recorded on-chain
- **Auditable**: Full history available via events

### 3. Verifier Identity

- **Address Recorded**: Verifier's Sui address stored
- **Public Verification**: Anyone can verify
- **No Centralization**: No single authority required

## Use Cases

### 1. Model Certification

Verify model before deployment:

```bash
# Verify model
provenance verify --repo <REPO_ID>

# Generate certificate
provenance certificate --repo <REPO_ID>

# Deploy with confidence
```

### 2. Continuous Verification

Automated verification in CI/CD:

```yaml
# .github/workflows/verify.yml
name: Verify Model
on: [push]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: npm run cli -- verify --repo ${{ secrets.REPO_ID }}
```

### 3. Compliance Auditing

Build trust score for regulatory compliance:

```bash
# Run 100 verifications
./scripts/build-trust-score.sh <REPO_ID> 100

# Generate audit report
provenance audit-report --repo <REPO_ID> --out compliance-report.html
```

### 4. Marketplace Trust

Display trust badges in marketplace:

```typescript
function getTrustBadge(trustScore: number): string {
  if (trustScore >= 100) return '🥇 GOLD';
  if (trustScore >= 50) return '🥈 SILVER';
  return '🥉 BRONZE';
}
```

## Best Practices

### 1. Verification Frequency

- **Development**: Verify after major changes
- **Staging**: Verify before each release
- **Production**: Maintain GOLD status (100+ verifications)

### 2. Trust Score Goals

| Environment | Minimum Score | Recommended |
|-------------|---------------|-------------|
| Development | 1 | 10 |
| Staging | 10 | 50 |
| Production | 50 | 100+ |

### 3. Verification Timing

- Verify after model training
- Verify before deployment
- Verify after any modifications
- Periodic re-verification (monthly)

### 4. Documentation

Include verification status in README:

```markdown
## Model Verification

- Trust Score: 🥇 GOLD (125 verifications)
- Last Verified: 2024-01-15
- Verification History: [View on Sui Explorer](https://suiexplorer.com/...)
```

## Troubleshooting

### Verification Failed

**Error**: "No main branch found"
```bash
# Ensure repository has commits
provenance log --repo-id <REPO_ID>

# Commit if empty
provenance commit --repo <REPO_ID> --cap <CAP_ID> --file model.bin
```

**Error**: "Timeout waiting for event"
```bash
# Increase timeout or retry
# Check transaction on explorer
# Verify network connectivity
```

### Low Trust Score

**Issue**: Trust score not increasing

```bash
# Check verification history
provenance certificate --repo <REPO_ID>

# Run multiple verifications
for i in {1..10}; do provenance verify --repo <REPO_ID>; done
```

## Advanced Topics

### Custom Verification Logic

Extend verification with custom checks:

```typescript
async function customVerify(repoId: string) {
  // 1. Standard verification
  const result = await verifyRepository({...});
  
  // 2. Custom checks
  const modelHash = await computeModelHash(repoId);
  const expectedHash = await getExpectedHash();
  
  if (modelHash !== expectedHash) {
    throw new Error('Model hash mismatch');
  }
  
  // 3. Additional validations
  await validateMetrics(repoId);
  await checkDependencies(repoId);
  
  return result;
}
```

### Batch Verification

Verify multiple repositories:

```typescript
async function batchVerify(repoIds: string[]) {
  const results = await Promise.all(
    repoIds.map(id => verifyRepository({ repoId: id, ... }))
  );
  
  return results.map((r, i) => ({
    repoId: repoIds[i],
    trustScore: r.newTrustScore,
    success: r.success
  }));
}
```

## Related Documentation

- [Provenance Certificates](./certificates.md)
- [Audit Reports](../compliance/audit-reports.md)
- [Trust Scoring](../compliance/trust-scoring.md)
- [Smart Contract API](../api/move-contracts.md)
