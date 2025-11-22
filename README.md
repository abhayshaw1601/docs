# AI Provenance Pro Documentation

## Overview

AI Provenance Pro is a blockchain-based infrastructure layer for AI model provenance, compliance, and monetization. Built on Sui blockchain and Walrus decentralized storage, it provides immutable proof of AI model authenticity, automated EU AI Act compliance, and fair creator compensation through smart contract-enforced royalties.

## Documentation Structure

### Getting Started
- [Installation Guide](./installation.md)
- [Quick Start](./quickstart.md)
- [Configuration](./configuration.md)

### Core Features
- [Repository Management](./features/repositories.md)
- [Model Versioning](./features/versioning.md)
- [TEE Verification](./features/verification.md)
- [Provenance Certificates](./features/certificates.md)
- [Fork & Royalties](./features/fork-royalties.md)
- [Marketplace](./features/marketplace.md)

### CLI Reference
- [Command Overview](./cli/overview.md)
- [create-repository](./cli/create-repository.md)
- [commit](./cli/commit.md)
- [verify](./cli/verify.md)
- [certificate](./cli/certificate.md)
- [fork](./cli/fork.md)
- [storefront](./cli/storefront.md)
- [pull](./cli/pull.md)
- [inspect](./cli/inspect.md)

### Architecture
- [System Architecture](./architecture/overview.md)
- [Smart Contracts](./architecture/smart-contracts.md)
- [Storage Layer](./architecture/storage.md)
- [Security Model](./architecture/security.md)

### Compliance
- [EU AI Act Compliance](./compliance/eu-ai-act.md)
- [Audit Reports](./compliance/audit-reports.md)
- [Trust Scoring](./compliance/trust-scoring.md)

### API Reference
- [TypeScript SDK](./api/typescript-sdk.md)
- [Move Contract API](./api/move-contracts.md)

### Guides
- [Creating Your First Repository](./guides/first-repository.md)
- [Verifying Model Authenticity](./guides/verification.md)
- [Monetizing Your Models](./guides/monetization.md)
- [Forking and Attribution](./guides/forking.md)

## Key Concepts

### Immutable Provenance
Every AI model committed to the system receives a cryptographic proof of authenticity that cannot be altered or deleted. This creates an immutable chain of custody from creation to deployment.

### Decentralized Storage
Models are sharded and stored across the Walrus decentralized storage network, ensuring censorship resistance and permanent availability without relying on centralized infrastructure.

### Automated Compliance
The system automatically generates EU AI Act compliance certificates, eliminating manual paperwork and reducing regulatory risk for AI developers and deployers.

### Fair Monetization
Smart contracts enforce automatic royalty payments to original creators when models are forked and sold, solving the open-source monetization problem.

## Quick Links

- [GitHub Repository](https://github.com/abhayshaw1601/move)
- [Sui Explorer](https://suiexplorer.com/txblock/)
- [Walrus Documentation](https://docs.walrus.site/)
- [Support & Community](./support.md)

## License

MIT License - See LICENSE file for details
