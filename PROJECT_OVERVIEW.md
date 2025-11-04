# Graffiti Cash - Project Overview

## Vision

Graffiti Cash is a proof-of-concept blockchain that enables anonymous free speech by allowing users to inscribe messages onto digital coins, inspired by the permanence and anonymity of real-world graffiti. This project explores whether digital money can serve as a substrate for censorship-resistant communication while maintaining user privacy.

## Problem Statement

Traditional digital communication platforms are centralized, subject to censorship, and often lack true anonymity. Meanwhile, existing blockchain "inscription" systems (like Bitcoin Ordinals) either sacrifice privacy or require complex infrastructure. Graffiti Cash seeks to demonstrate that:

1. **Anonymous inscription** is possible on a coin-based blockchain
2. **Consistent identity tagging** allows users to build reputation without revealing identity
3. **Energy-efficient** implementation is achievable without proof-of-work bloat
4. **Holder-only readability** preserves privacy while maintaining immutability

## Core Concept

Graffiti Cash extends a UTXO-based blockchain (Bitcoin) with metadata that travels with individual coins. Each coin can carry an encrypted inscription that:

- Is readable only by the current coin holder
- Contains an anonymous but consistent author tag
- Persists immutably through transactions
- Limits message size to encourage concise expression (280 characters)

## Key Innovations

### 1. Anonymous but Consistent Identity Tags

Authors generate a secret value once, then derive their "graffiti tag" as:
```
tag = SHA256(author_secret)
```

This creates:
- **Anonymity**: No one can link the tag to a real-world identity
- **Consistency**: All inscriptions by the same author share the same tag
- **Provability**: Authors can later prove ownership by revealing their secret
- **Simplicity**: No complex cryptographic protocols required

### 2. Holder-Only Readable Inscriptions

Messages are encrypted using Elliptic Curve Integrated Encryption Scheme (ECIES):
```
shared_secret = ECDH(author_private_key, recipient_public_key)
encrypted_message = AES-256-GCM(shared_secret, message)
```

When a coin is forwarded:
- Current holder decrypts the message
- Re-encrypts for the new recipient
- Original tag and timestamp remain immutable

This ensures:
- Only the current coin holder can read inscriptions
- Messages travel with coins through the transaction chain
- Privacy is preserved at each hop

### 3. Immutable Attribution

Each inscription contains immutable metadata:
- **Tag**: Original author's identifier (32 bytes)
- **Timestamp**: When inscription was created (8 bytes)
- **Message**: The actual graffiti content (max 280 bytes plaintext)

While the encryption layer changes with each transfer, the core attribution data never changes, creating an immutable record of who wrote what and when.

## Architecture Overview

### Data Structures

```
GraffitiMetadata {
    encrypted_message: bytes[]      // AES-256-GCM encrypted, max 280 chars plaintext
    author_pubkey: CPubKey          // For ECDH key derivation (33 bytes)
    tag: uint256                    // SHA256 hash of author secret (32 bytes)
    timestamp: uint64               // Unix timestamp (8 bytes)
    version: uint8                  // Protocol version (1 byte)
}

CTxOut {                            // Bitcoin transaction output (modified)
    nValue: CAmount                 // Amount of coins
    scriptPubKey: CScript           // Spending conditions
    graffiti: Optional<GraffitiMetadata>  // NEW: Optional graffiti
}
```

### Cryptographic Components

**Tag Generation:**
- Author generates random 256-bit secret (once)
- Stores secret in wallet database
- Computes tag = SHA256(secret)
- Uses same tag for all inscriptions

**Message Encryption:**
- Uses Bitcoin's existing secp256k1 elliptic curve
- ECDH for shared secret derivation
- AES-256-GCM for authenticated encryption
- Standard crypto libraries (OpenSSL)

**Re-encryption on Forward:**
- Holder decrypts with their private key
- Generates new shared secret with recipient's public key
- Re-encrypts message
- Preserves original tag and timestamp

### Transaction Flow

```
1. Alice creates inscription:
   - Generates/retrieves author_secret
   - Computes tag = SHA256(author_secret)
   - Gets Bob's public key from address
   - Encrypts message for Bob
   - Creates transaction with graffiti metadata
   - Broadcasts to network

2. Bob receives coin:
   - Wallet detects incoming transaction with graffiti
   - Derives shared secret using Bob's private key + Alice's public key
   - Decrypts message automatically
   - Displays graffiti in wallet UI

3. Bob forwards to Charlie:
   - Bob creates new transaction to Charlie
   - Decrypts Alice's message (Bob can read it)
   - Re-encrypts for Charlie's public key
   - Attaches metadata with NEW encryption, SAME tag/timestamp
   - Charlie receives and can decrypt
```

### Consensus Rules

- **Metadata size limit**: 280 bytes plaintext (enforced at consensus layer)
- **Optional graffiti**: Transactions without graffiti remain valid
- **Backward compatibility**: Non-upgraded nodes can validate blocks (soft fork approach)
- **Tag format**: Must be 32-byte SHA256 hash
- **Timestamp**: Must be reasonable (within block time window)

## Technical Foundation

**Base:** Bitcoin Core (testnet fork)
- Proven UTXO model
- Established cryptographic primitives
- Mature codebase
- Active developer community

**Key Modifications:**
- `src/primitives/transaction.h` - Add GraffitiMetadata to CTxOut
- `src/consensus/consensus.h` - Add metadata size constants
- `src/validation.cpp` - Add graffiti validation rules
- `src/wallet/` - Extend wallet for author identity management
- `src/rpc/` - Add graffiti-specific RPC commands

**New Components:**
- `src/graffiti/metadata.h` - Graffiti data structures
- `src/graffiti/crypto.h` - Encryption/decryption helpers
- `src/graffiti/tags.h` - Tag generation and verification
- `src/graffiti/index.h` - Tag history indexing

## Use Cases

### 1. Anonymous Whistleblowing
- Inscribe evidence or claims onto coins
- Consistent tag builds credibility over time
- Recipient-only reading protects sensitive information

### 2. Censorship-Resistant Publishing
- Short messages (280 chars) like Twitter
- No central authority can delete inscriptions
- Anonymous authorship protects writers

### 3. Cryptographic Art & Culture
- Digital equivalent of street art tags
- Build reputation through consistent tagging
- Privacy-preserving artistic expression

### 4. Research Platform
- Study anonymous communication patterns
- Analyze tag-based reputation systems
- Explore privacy-preserving social networks

## Privacy Model

| Aspect | Privacy Level | Notes |
|--------|---------------|-------|
| **Author identity** | Anonymous | Tag reveals nothing about real identity |
| **Message content** | Private | Only current holder can read |
| **Transaction graph** | Pseudonymous | Standard Bitcoin privacy |
| **Tag linkability** | Public | All messages by author linked by tag |
| **Timing** | Public | Timestamps visible on blockchain |
| **Recipient** | Pseudonymous | Standard Bitcoin address privacy |

## Limitations (PoC Scope)

This proof-of-concept intentionally excludes:
- **Multimedia content**: Text only (280 ASCII characters)
- **Graffiti chains**: Single inscription per coin (future: multiple layers)
- **True immutable encryption**: Re-encryption required on forward (future: encryption onion)
- **Content moderation**: No filtering (by design)
- **Mobile wallets**: Desktop/web only for PoC
- **Production security**: Testnet only, not audited

## Success Criteria

The proof-of-concept is successful if it demonstrates:

1. **Anonymous inscription** ✓
   - Users can inscribe messages with author tags
   - Tags are not linkable to real identities
   - Consistent tagging works across multiple inscriptions

2. **Holder-only readability** ✓
   - Only current coin holder can decrypt messages
   - Encryption persists through transaction forwarding
   - No unauthorized parties can read inscriptions

3. **Immutable attribution** ✓
   - Original tag and timestamp never change
   - Message content cannot be altered
   - Blockchain provides tamper-proof record

4. **Energy efficiency** ✓
   - Transaction size impact measured and documented
   - No significant computational overhead
   - Comparable to standard Bitcoin transactions

5. **Usable interface** ✓
   - Basic wallet can inscribe messages
   - Users can view their graffiti history
   - Tag-based filtering works

## Future Directions

### Phase 2 (Post-PoC)
- Graffiti chains (multiple inscriptions per coin)
- Multimedia support (images, small files)
- Mobile wallet implementation
- Enhanced privacy (true immutable encryption)
- Tag reputation systems

### Phase 3 (Research)
- Zero-knowledge proofs for author verification
- Decentralized content discovery
- Cross-chain graffiti bridging
- Economic analysis of inscription markets

### Phase 4 (Production)
- Security audits
- Mainnet deployment considerations
- Regulatory analysis
- Community governance

## Philosophy

Graffiti Cash embodies the principle that money is more than a store of value—it's a medium of exchange for ideas as well as goods. By inscribing free speech onto the substrate of digital currency, we create a system where:

- **Speech is as permanent as money**
- **Anonymity protects the speaker**
- **Reputation can be built over time**
- **No central authority can censor**

Like physical graffiti, digital graffiti on coins is:
- **Public in medium** (blockchain visible to all)
- **Private in content** (encrypted to holder)
- **Anonymous in authorship** (tag-based identity)
- **Permanent in nature** (immutable ledger)

## Open Questions

1. **Economic implications**: Do inscriptions affect coin fungibility?
2. **Legal considerations**: Are inscribed coins still "currency"?
3. **Scalability**: How do inscriptions impact blockchain size over time?
4. **Social dynamics**: What culture emerges around graffiti tags?
5. **Adversarial behavior**: How to handle spam or abuse?

These questions are intentionally left open for research and community discussion.

## License & Contribution

This is an experimental research project. Code will be released under MIT license. Contributions welcome after PoC completion.

---

**Version**: 0.1.0-alpha  
**Last Updated**: 2025-11-04  
**Status**: Proof of Concept - Development Phase
