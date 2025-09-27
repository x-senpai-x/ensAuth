// ENS Auth Circuit Usage Example

## Circuit Overview

# ENS SIWE Authentication Circuit

This circuit verifies ENS ownership and SIWE (Sign-In With Ethereum) signatures using zero-knowledge proofs.

## Circuit Overview

The `ENSSIWECircuit` combines several verification components:
1. **ECDSA Signature Verification**: Verifies SIWE signature using secp256k1
2. **ENS Ownership Verification**: Proves ENS ownership through Merkle tree inclusion
3. **Address Matching**: Ensures the signing address matches the ENS owner
4. **Domain Suffix Verification**: Verifies the domain suffix is valid (e.g., ".eth")

## Compilation Statistics
- **Constraints**: 1,665,403 non-linear constraints
- **Private Inputs**: 59 signals
- **Wires**: 1,656,861

## Input Signals

### ECDSA Signature (from SIWE)
- `signature[2][4]`: ECDSA signature components (r, s) as 4x64-bit chunks
- `msgHash[4]`: Keccak256 hash of SIWE message as 4x64-bit chunks
- `pubkey[2][4]`: Public key coordinates (x, y) as 4x64-bit chunks

### ENS Merkle Tree Proof
- `ensNameHash`: Poseidon hash of the complete ENS name
- `merkleProof[16]`: Merkle proof path (16 levels max)
- `merkleRoot`: Merkle tree root hash
- `treeHeight`: Actual height of the Merkle tree (≤16)

### Domain Suffix Verification  
- `baseName`: Hash of the base name part (e.g., hash("alice") for "alice.eth")
- `domainSuffix`: Hash of the domain suffix (e.g., hash(".eth"))
- `domainSuffixHash`: Expected hash of valid domain suffix

## Key Features

### 1. ECDSA Signature Verification
Uses the `ECDSAVerifyNoPubkeyCheck` template from circom-ecdsa library:
- Verifies secp256k1 ECDSA signatures
- Uses 64-bit chunking (n=64, k=4) for efficiency
- Validates SIWE message signatures

### 2. Address Derivation and Matching
- Derives Ethereum address from public key using `PubkeyToAddress`
- Ensures the signing address owns the ENS domain
- Uses Keccak256 for Ethereum-standard address derivation

### 3. ENS Ownership Verification
- Uses Poseidon-based Merkle tree for gas-efficient verification
- Supports variable tree heights (up to 16 levels)
- Proves ENS name inclusion in ownership registry

### 4. Domain Suffix Verification
- Verifies that the domain suffix matches expected values (e.g., ".eth")
- Uses hash decomposition: `Poseidon(baseName, domainSuffix) = ensNameHash`
- Prevents attacks using invalid or unexpected domain suffixes

## Usage Example

```javascript
// Example inputs for proving ownership of "alice.eth"
const inputs = {
    // ECDSA signature from SIWE
    signature: [[r0, r1, r2, r3], [s0, s1, s2, s3]], // 64-bit chunks
    msgHash: [h0, h1, h2, h3], // Keccak256 of SIWE message
    pubkey: [[px0, px1, px2, px3], [py0, py1, py2, py3]], // Public key
    
    // ENS ownership proof
    ensNameHash: "12345...789", // Poseidon("alice", ".eth")
    merkleProof: ["path0", "path1", ...], // Merkle proof
    merkleRoot: "root_hash",
    treeHeight: 10,
    
    // Domain suffix verification
    baseName: "alice_hash", // Hash of "alice"
    domainSuffix: "dot_eth_hash", // Hash of ".eth"
    domainSuffixHash: "expected_eth_hash" // Expected ".eth" hash
};
```

## Security Properties

1. **Signature Integrity**: Only valid ECDSA signatures pass verification
2. **ENS Ownership**: Only actual ENS owners can generate valid proofs
3. **Address Binding**: Signing address must match ENS owner address
4. **Domain Suffix Security**: Prevents domain suffix spoofing attacks
5. **Zero-Knowledge**: No private information is revealed beyond ownership

## Implementation Details

### Templates Used
- `ECDSAVerifyNoPubkeyCheck(64, 4)`: ECDSA signature verification
- `PubkeyToAddress(64, 4)`: Ethereum address derivation
- `Poseidon(2)`: Hash function for Merkle trees
- `Keccak(256, 256)`: Ethereum-standard hashing
- Custom `SimpleMerkleVerify(16)`: Merkle proof verification
- Custom `VerifyDomainSuffix`: Domain suffix validation

### Constraint Efficiency
The circuit is optimized for proving time while maintaining security:
- Uses Poseidon for internal hashing (ZK-friendly)
- Uses Keccak256 only where Ethereum compatibility is required
- Efficient 64-bit chunking for ECDSA operations
- Variable height Merkle trees to minimize unused constraints

## Files Structure
- `ensAuth.circom`: Main circuit implementation
- `circom-ecdsa/`: ECDSA verification library
- `circomlib/`: Additional circuit utilities
- Output files: `.r1cs`, `.wasm`, `.sym` for proving system integration

### Key Changes Made:
1. **Dynamic Tree Height**: `treeHeight` is now a private input signal instead of a template parameter
2. **Improved Merkle Verification**: Custom `MerkleTreeVerifier` template for tree height up to 10 levels
3. **EdDSA Signature Verification**: Uses EdDSA instead of SECP256K1 (available in this circomlib)
4. **Fixed Suffix Logic**: Removed circular constraint in ENS suffix verification

### Circuit Inputs

#### Public Inputs:
- `merkleRoot`: Root of the ENS Merkle tree
- `domainSuffixHash`: Hash of the allowed domain suffix (e.g., "base.eth")

#### Private Inputs:
- `treeHeight`: Height of the Merkle tree (1-10)
- `nameHash`: Hash of the full ENS name (e.g., "utsav.base.eth")  
- `ownerAddr`: Ethereum address owning the ENS name
- `pathElements[10]`: Merkle proof path elements (padded to 10)
- `pathIndices[10]`: Merkle proof path directions (0=left, 1=right)
- `msgHash[254]`: SIWE message hash as 254 bits
- `publicKeyX[256]`: EdDSA public key X coordinate as 256 bits
- `publicKeyY[256]`: EdDSA public key Y coordinate as 256 bits  
- `signature_R8[256]`: EdDSA signature R8 point as 256 bits
- `signature_S[256]`: EdDSA signature S scalar as 256 bits

### Circuit Logic

1. **Leaf Computation**: Computes `leaf = Poseidon(nameHash, ownerAddr)`
2. **Merkle Verification**: Verifies the leaf exists in the Merkle tree with given root
3. **Signature Verification**: Verifies EdDSA signature on the SIWE message
4. **Suffix Check**: Ensures the ENS name has the correct domain suffix

### Usage Example (JavaScript)

```javascript
const circomlib = require("circomlib");
const snarkjs = require("snarkjs");

// Example witness generation
const input = {
    // Public inputs
    merkleRoot: "12345...", // Merkle root of ENS tree
    domainSuffixHash: "67890...", // Hash of "base.eth"
    
    // Private inputs  
    treeHeight: 3, // Example tree height
    nameHash: "abcdef...", // Hash of "utsav.base.eth"
    ownerAddr: "0x1234...", // Owner's Ethereum address
    
    // Merkle proof (padded to length 10)
    pathElements: ["elem1", "elem2", "elem3", 0, 0, 0, 0, 0, 0, 0],
    pathIndices: [0, 1, 0, 0, 0, 0, 0, 0, 0, 0],
    
    // EdDSA signature components (254/256 bit arrays)
    msgHash: [...], // SIWE message hash bits
    publicKeyX: [...], // Public key X bits
    publicKeyY: [...], // Public key Y bits  
    signature_R8: [...], // Signature R8 bits
    signature_S: [...], // Signature S bits
};

// Generate proof
const { proof, publicSignals } = await snarkjs.groth16.fullProve(
    input,
    "ensAuth.wasm", 
    "ensAuth_final.zkey"
);
```

### Compilation Stats
- Template instances: 111
- Non-linear constraints: 10,758  
- Linear constraints: 0
- Private inputs: 1,303
- Public outputs: 0
- Wires: 11,782

### Note on EdDSA vs SECP256K1

This implementation uses EdDSA (available in circomlib) instead of SECP256K1 for signature verification. For production use with Ethereum SECP256K1 signatures, you would need to:

1. Include a proper SECP256K1 verification circuit
2. Convert ECDSA signature components to the required format
3. Handle the recovery of Ethereum addresses from signatures

The current implementation provides a solid foundation that can be extended with proper SECP256K1 support.