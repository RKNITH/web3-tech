# ⛓️ Web3 Technology — Complete Industry Standard Guide

> A comprehensive, deep-theory reference for building decentralized applications (dApps), smart contracts, DeFi protocols, NFTs, and blockchain infrastructure.  
> Every major Web3 concept, tool, and pattern — with JavaScript/Solidity code examples.

---

## Table of Contents

1. [Web3 Philosophy & Architecture](#1-web3-philosophy--architecture)
2. [Blockchain Fundamentals](#2-blockchain-fundamentals)
3. [Ethereum & EVM Deep Dive](#3-ethereum--evm-deep-dive)
4. [Solidity Smart Contracts](#4-solidity-smart-contracts)
5. [Smart Contract Security](#5-smart-contract-security)
6. [Hardhat Development Environment](#6-hardhat-development-environment)
7. [Testing Smart Contracts](#7-testing-smart-contracts)
8. [Smart Contract Deployment & Upgrades](#8-smart-contract-deployment--upgrades)
9. [Web3.js & Ethers.js](#9-web3js--ethersjs)
10. [Wallets & Key Management](#10-wallets--key-management)
11. [ERC Token Standards](#11-erc-token-standards)
12. [DeFi — Decentralized Finance](#12-defi--decentralized-finance)
13. [NFTs — Non-Fungible Tokens](#13-nfts--non-fungible-tokens)
14. [Decentralized Storage (IPFS & Arweave)](#14-decentralized-storage-ipfs--arweave)
15. [Oracles & Chainlink](#15-oracles--chainlink)
16. [The Graph — Blockchain Indexing](#16-the-graph--blockchain-indexing)
17. [Layer 2 Scaling Solutions](#17-layer-2-scaling-solutions)
18. [Cross-Chain Bridges](#18-cross-chain-bridges)
19. [DAOs — Decentralized Autonomous Organizations](#19-daos--decentralized-autonomous-organizations)
20. [Frontend dApp Development](#20-frontend-dapp-development)
21. [Gas Optimization](#21-gas-optimization)
22. [MEV — Maximal Extractable Value](#22-mev--maximal-extractable-value)
23. [Zero-Knowledge Proofs](#23-zero-knowledge-proofs)
24. [Web3 Backend & Infrastructure](#24-web3-backend--infrastructure)
25. [Web3 DevOps & Production Checklist](#25-web3-devops--production-checklist)

---

## 1. Web3 Philosophy & Architecture

### Theory

**Web1** (1990s–2000s): Read-only web. Static HTML pages. Users consumed content.

**Web2** (2000s–present): Read-write web. Social media, user-generated content. Platforms (Google, Facebook, Amazon) own the data and infrastructure. Users are the product.

**Web3** (emerging): Read-write-own web. Users own their data, assets, and identity. No central authority controls the platform. Powered by blockchain, cryptography, and decentralized protocols.

**Core Web3 Principles:**

| Principle | Description |
|-----------|-------------|
| **Decentralization** | No single point of control or failure |
| **Trustlessness** | Rules enforced by code, not institutions |
| **Permissionlessness** | Anyone can participate without approval |
| **Transparency** | All transactions publicly verifiable |
| **Self-sovereignty** | Users control their own assets and identity |
| **Censorship Resistance** | No authority can block transactions |
| **Composability** | Protocols interoperate like LEGO bricks |

**Web2 vs Web3 Architecture:**

```
Web2:
  User → Browser → API Server → Database (owned by company)
                ↓
          Company controls data, can ban users, can shut down

Web3:
  User → Browser/dApp → Smart Contract (on-chain logic)
                     ↓
          Blockchain (decentralized, no owner, always on)
          IPFS (decentralized storage)
          User owns their wallet/assets
```

**The Blockchain Trilemma** (Vitalik Buterin):
A blockchain can only optimize for two of three properties simultaneously:
- **Security**: Resistant to attacks
- **Decentralization**: No central control
- **Scalability**: High throughput

Bitcoin/Ethereum prioritize Security + Decentralization.  
Solana prioritizes Security + Scalability (more centralized validators).  
Layer 2s solve this by inheriting L1 security while scaling off-chain.

### Code Example — Connecting to the Blockchain

```javascript
// web3-setup.js — Basic Web3 connection setup
const { ethers } = require('ethers');

// ─── Provider Types ───────────────────────────────────────────
// 1. JsonRPC Provider — Connect to a node (Infura, Alchemy, local)
const infuraProvider = new ethers.JsonRpcProvider(
  `https://mainnet.infura.io/v3/${process.env.INFURA_KEY}`
);

// 2. Alchemy Provider (recommended — more reliable, has extras)
const alchemyProvider = new ethers.JsonRpcProvider(
  `https://eth-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`
);

// 3. WebSocket Provider — For real-time event listening
const wsProvider = new ethers.WebSocketProvider(
  `wss://eth-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`
);

// 4. Browser Provider — Connect to MetaMask in dApp
async function connectMetaMask() {
  if (!window.ethereum) {
    throw new Error('MetaMask not installed');
  }
  const provider = new ethers.BrowserProvider(window.ethereum);
  const signer = await provider.getSigner();
  const address = await signer.getAddress();
  return { provider, signer, address };
}

// ─── Basic Blockchain Queries ─────────────────────────────────
async function getBlockchainInfo() {
  const provider = alchemyProvider;

  const [blockNumber, gasPrice, balance, block] = await Promise.all([
    provider.getBlockNumber(),
    provider.getFeeData(),
    provider.getBalance('vitalik.eth'),           // ENS resolution
    provider.getBlock('latest'),
  ]);

  return {
    currentBlock: blockNumber,
    baseFeePerGas: ethers.formatUnits(gasPrice.gasPrice, 'gwei') + ' gwei',
    vitalikBalance: ethers.formatEther(balance) + ' ETH',
    blockTimestamp: new Date(block.timestamp * 1000).toISOString(),
    blockHash: block.hash,
    transactions: block.transactions.length,
  };
}
```

---

## 2. Blockchain Fundamentals

### Theory

A **blockchain** is a distributed ledger — a database that is simultaneously maintained by thousands of computers (nodes) with no central authority. It is:
- **Immutable**: Once data is written, it cannot be changed without rewriting all subsequent blocks (computationally infeasible)
- **Transparent**: Every transaction is visible to everyone
- **Append-only**: New data is added in blocks; nothing is deleted

**How a Block Works:**

```
Block N:
┌──────────────────────────────────────────────┐
│ Block Header                                 │
│   previousHash: "0xabc123..."  ← Links to N-1│
│   merkleRoot:   "0xdef456..."  ← Hash of txs │
│   timestamp:    1699999999                   │
│   nonce:        39847234       ← PoW answer  │
│   hash:         "0x000abc..."  ← This block  │
├──────────────────────────────────────────────┤
│ Transactions                                 │
│   Tx1: Alice → Bob: 1 ETH                   │
│   Tx2: Carol → Dave: 0.5 ETH                │
│   Tx3: Deploy Contract 0x...                │
└──────────────────────────────────────────────┘
```

**Consensus Mechanisms:**

**Proof of Work (PoW)** — Bitcoin, pre-merge Ethereum:
- Miners compete to solve a cryptographic puzzle (find nonce where hash < target)
- Winner adds the block and receives block reward
- Energy-intensive but battle-tested
- Attack requires 51% of total hash power

**Proof of Stake (PoS)** — Post-merge Ethereum, Solana, Cardano:
- Validators stake (lock) ETH as collateral
- Randomly selected (weighted by stake) to propose blocks
- Dishonest validators lose their stake (slashing)
- Energy-efficient (99.95% less than PoW)
- Attack requires 33%+ of staked ETH ($40B+)

**Cryptographic Primitives:**

**Hash Functions (SHA-256, Keccak-256)**:
- Any input → fixed-length output
- Same input always → same output
- Tiny input change → completely different output
- Impossible to reverse (pre-image resistance)
- Collision-resistant (practically impossible to find two inputs with same hash)

**Elliptic Curve Cryptography (secp256k1)**:
- Private key (256-bit random number) → Public key → Ethereum Address
- Private key signs transactions; public key verifies signature
- Computationally infeasible to derive private key from public key

### Code Example — Blockchain Cryptography in JavaScript

```javascript
const { ethers } = require('ethers');
const crypto = require('crypto');

// ─── Key Generation ────────────────────────────────────────────
function generateWallet() {
  const wallet = ethers.Wallet.createRandom();
  return {
    privateKey: wallet.privateKey,     // 32 bytes — KEEP SECRET
    publicKey: wallet.publicKey,       // 64 bytes — safe to share
    address: wallet.address,           // 20 bytes — your "account number"
    mnemonic: wallet.mnemonic.phrase,  // 12 words — KEEP SECRET
  };
}

// ─── Hash Functions ────────────────────────────────────────────
function demonstrateHashing() {
  const input1 = 'Hello, Web3!';
  const input2 = 'Hello, Web3.';  // Just a period difference

  // Keccak-256 (used in Ethereum)
  const hash1 = ethers.keccak256(ethers.toUtf8Bytes(input1));
  const hash2 = ethers.keccak256(ethers.toUtf8Bytes(input2));

  console.log('Input 1:', input1);
  console.log('Hash  1:', hash1);
  console.log('Input 2:', input2);
  console.log('Hash  2:', hash2);
  // Completely different hashes for similar inputs
}

// ─── Digital Signatures ───────────────────────────────────────
async function signAndVerify() {
  const wallet = new ethers.Wallet(process.env.PRIVATE_KEY);

  const message = 'I authorize this transaction';

  // Sign: creates a signature using private key
  const signature = await wallet.signMessage(message);
  console.log('Signature:', signature);

  // Verify: recover signer's address from message + signature
  const recoveredAddress = ethers.verifyMessage(message, signature);
  console.log('Signer address:', recoveredAddress);
  console.log('Match:', recoveredAddress.toLowerCase() === wallet.address.toLowerCase());
}

// ─── Merkle Tree ──────────────────────────────────────────────
// Used in blockchains to efficiently verify transaction inclusion
class MerkleTree {
  constructor(leaves) {
    this.leaves = leaves.map(l => ethers.keccak256(ethers.toUtf8Bytes(l)));
    this.tree = this.buildTree(this.leaves);
  }

  buildTree(leaves) {
    if (leaves.length === 1) return leaves;

    const nextLevel = [];
    for (let i = 0; i < leaves.length; i += 2) {
      const left = leaves[i];
      const right = leaves[i + 1] || left;
      // Sort to ensure deterministic ordering
      const pair = [left, right].sort();
      nextLevel.push(ethers.keccak256(ethers.concat(pair)));
    }

    return [...this.buildTree(nextLevel), ...leaves];
  }

  get root() {
    return this.tree[0];
  }

  // Generate proof that a leaf is in the tree
  getProof(leaf) {
    const leafHash = ethers.keccak256(ethers.toUtf8Bytes(leaf));
    let index = this.leaves.indexOf(leafHash);
    const proof = [];

    let levelLeaves = this.leaves;
    while (levelLeaves.length > 1) {
      const siblingIndex = index % 2 === 0 ? index + 1 : index - 1;
      if (siblingIndex < levelLeaves.length) {
        proof.push(levelLeaves[siblingIndex]);
      }
      index = Math.floor(index / 2);
      levelLeaves = levelLeaves.filter((_, i) => i % 2 === 0).map((l, i) => {
        const r = levelLeaves[i * 2 + 1] || l;
        return ethers.keccak256(ethers.concat([l, r].sort()));
      });
    }

    return proof;
  }
}

// Used in NFT whitelists, airdrops — verify inclusion without revealing full list
const whitelist = ['alice@eth', 'bob@eth', 'carol@eth'];
const tree = new MerkleTree(whitelist);
console.log('Merkle Root:', tree.root);
console.log('Proof for alice:', tree.getProof('alice@eth'));
```

---

## 3. Ethereum & EVM Deep Dive

### Theory

**Ethereum** is a programmable blockchain — a "world computer" where anyone can deploy code (smart contracts) that runs deterministically on every node.

**Ethereum Virtual Machine (EVM)**:
- A sandboxed, deterministic execution environment
- Runs smart contract bytecode
- Every node runs the same computation and arrives at the same state
- Stack-based VM with 256-bit word size (optimized for cryptographic operations)
- Gas metering prevents infinite loops and DoS attacks

**Ethereum Account Types:**

| Type | Description | Has Code | Controlled By |
|------|-------------|----------|--------------|
| **EOA** (Externally Owned Account) | Regular wallet | No | Private key |
| **Contract Account** | Smart contract | Yes | Code logic |

**Transaction Lifecycle:**
```
1. User creates transaction (to, value, data, gasLimit, maxFeePerGas)
2. User signs with private key
3. Transaction broadcast to mempool (pending transactions)
4. Validator picks transaction (higher fee = priority)
5. EVM executes transaction, updates state
6. Transaction included in block
7. Block finalized (irreversible after ~12 minutes)
```

**Gas System (EIP-1559)**:
- **Base Fee**: Algorithmically set by network congestion. Burned (destroyed).
- **Priority Fee (Tip)**: Goes to validator. User sets this.
- **Max Fee**: Maximum user will pay. Refund if actual cost is lower.
- `Total Cost = (baseFee + priorityFee) × gasUsed`
- Gas limit for simple ETH transfer: 21,000
- Gas limit for complex DeFi interaction: 200,000–500,000

**Ethereum Storage:**
- **Storage**: Persistent key-value store per contract. Most expensive.
- **Memory**: Temporary within a function call. Cheaper.
- **Calldata**: Read-only input data. Cheapest.
- **Stack**: 1024-element deep. Cheapest but limited.

### Code Example — Interacting with Ethereum

```javascript
const { ethers } = require('ethers');

// ─── Transaction Construction & Sending ───────────────────────
async function sendTransaction(privateKey, toAddress, amountEth) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
  const wallet = new ethers.Wallet(privateKey, provider);

  // Get current fee data (EIP-1559)
  const feeData = await provider.getFeeData();

  const tx = await wallet.sendTransaction({
    to: toAddress,
    value: ethers.parseEther(amountEth.toString()),
    // EIP-1559 fee structure
    maxFeePerGas: feeData.maxFeePerGas,
    maxPriorityFeePerGas: feeData.maxPriorityFeePerGas,
    gasLimit: 21000,  // Simple ETH transfer always costs 21,000 gas
  });

  console.log('Transaction hash:', tx.hash);
  console.log('Explorer:', `https://etherscan.io/tx/${tx.hash}`);

  // Wait for confirmation (1 block = ~12 seconds on Ethereum)
  const receipt = await tx.wait(1);

  console.log('Confirmed in block:', receipt.blockNumber);
  console.log('Gas used:', receipt.gasUsed.toString());
  console.log('Total fee:', ethers.formatEther(receipt.gasUsed * receipt.gasPrice), 'ETH');

  return receipt;
}

// ─── Reading Blockchain State ──────────────────────────────────
async function analyzeAddress(address) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);

  const [balance, txCount, code] = await Promise.all([
    provider.getBalance(address),
    provider.getTransactionCount(address),
    provider.getCode(address),
  ]);

  const isContract = code !== '0x';

  return {
    address,
    balance: ethers.formatEther(balance) + ' ETH',
    transactionCount: txCount,
    isContract,
    contractCode: isContract ? code.substring(0, 20) + '...' : null,
  };
}

// ─── Event Listening ──────────────────────────────────────────
async function watchPendingTransactions() {
  const wsProvider = new ethers.WebSocketProvider(process.env.WSS_URL);

  // Watch for new blocks
  wsProvider.on('block', async (blockNumber) => {
    const block = await wsProvider.getBlock(blockNumber, true);
    console.log(`New block #${blockNumber}: ${block.transactions.length} transactions`);
  });

  // Watch for specific address activity
  wsProvider.on({
    address: '0xYourContractAddress',
    topics: [],
  }, (log) => {
    console.log('Contract event:', log);
  });
}

// ─── ENS (Ethereum Name Service) Resolution ───────────────────
async function resolveENS(name) {
  const provider = new ethers.JsonRpcProvider(process.env.MAINNET_RPC);

  // Forward: vitalik.eth → 0xd8dA...
  const address = await provider.resolveName(name);

  // Reverse: 0xd8dA... → vitalik.eth
  const ensName = await provider.lookupAddress(address);

  return { name, address, ensName };
}
```

---

## 4. Solidity Smart Contracts

### Theory

**Solidity** is the primary language for writing Ethereum smart contracts. It is:
- Statically typed
- Compiled to EVM bytecode
- Inspired by C++, Python, and JavaScript
- Deterministic (same inputs always produce same outputs)

**Key Concepts:**

**State Variables**: Stored permanently on the blockchain (in contract storage). Each write costs gas.

**Functions**:
- `view`: Read-only, doesn't modify state, no gas if called externally
- `pure`: Doesn't read or modify state
- `payable`: Can receive ETH
- No modifier: Can modify state, costs gas

**Visibility**:
- `public`: Accessible from everywhere; auto-generates getter
- `private`: Only within the contract
- `internal`: Contract and derived contracts
- `external`: Only from outside the contract (cheaper for large data)

**Special Variables**:
- `msg.sender`: Address that called the function
- `msg.value`: ETH sent with the call (in wei)
- `block.timestamp`: Current block timestamp
- `block.number`: Current block number

### Code Example — Complete Smart Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";
import "@openzeppelin/contracts/security/Pausable.sol";
import "@openzeppelin/contracts/utils/math/SafeMath.sol";

/**
 * @title DecentralizedMarketplace
 * @notice A trustless marketplace for buying and selling items
 * @dev Demonstrates Solidity patterns: mappings, events, modifiers, structs
 */
contract DecentralizedMarketplace is Ownable, ReentrancyGuard, Pausable {
    using SafeMath for uint256;

    // ─── State Variables ──────────────────────────────────────
    uint256 public listingFee = 0.01 ether;
    uint256 public platformFeePercent = 250;  // 2.5% in basis points
    uint256 private _itemIdCounter;

    // ─── Structs ──────────────────────────────────────────────
    struct Item {
        uint256 id;
        address payable seller;
        address buyer;
        string title;
        string description;
        string imageIPFSHash;
        uint256 price;
        ItemStatus status;
        uint256 createdAt;
    }

    enum ItemStatus { Listed, Sold, Cancelled }

    // ─── Mappings ─────────────────────────────────────────────
    mapping(uint256 => Item) public items;
    mapping(address => uint256[]) public sellerItems;
    mapping(address => uint256) public pendingWithdrawals;

    // ─── Events ───────────────────────────────────────────────
    // Events are stored in transaction logs — cheap storage, not queryable by contracts
    event ItemListed(
        uint256 indexed itemId,
        address indexed seller,
        uint256 price,
        string title
    );
    event ItemSold(
        uint256 indexed itemId,
        address indexed seller,
        address indexed buyer,
        uint256 price
    );
    event ItemCancelled(uint256 indexed itemId, address indexed seller);
    event ListingFeeUpdated(uint256 oldFee, uint256 newFee);

    // ─── Modifiers ────────────────────────────────────────────
    modifier itemExists(uint256 itemId) {
        require(items[itemId].seller != address(0), "Item does not exist");
        _;
    }

    modifier onlySeller(uint256 itemId) {
        require(items[itemId].seller == msg.sender, "Not the seller");
        _;
    }

    modifier isListed(uint256 itemId) {
        require(items[itemId].status == ItemStatus.Listed, "Item not available");
        _;
    }

    // ─── Constructor ──────────────────────────────────────────
    constructor() Ownable(msg.sender) {}

    // ─── Core Functions ───────────────────────────────────────

    /**
     * @notice List an item for sale
     * @param title Item title
     * @param description Item description
     * @param imageIPFSHash IPFS hash of item images
     * @param price Sale price in wei
     */
    function listItem(
        string calldata title,
        string calldata description,
        string calldata imageIPFSHash,
        uint256 price
    ) external payable whenNotPaused {
        require(msg.value == listingFee, "Incorrect listing fee");
        require(price > 0, "Price must be greater than zero");
        require(bytes(title).length > 0, "Title cannot be empty");
        require(bytes(title).length <= 100, "Title too long");
        require(price <= 1000 ether, "Price exceeds maximum");

        // Increment counter (0 is reserved for "not found")
        unchecked { _itemIdCounter++; }
        uint256 itemId = _itemIdCounter;

        items[itemId] = Item({
            id: itemId,
            seller: payable(msg.sender),
            buyer: address(0),
            title: title,
            description: description,
            imageIPFSHash: imageIPFSHash,
            price: price,
            status: ItemStatus.Listed,
            createdAt: block.timestamp
        });

        sellerItems[msg.sender].push(itemId);

        // Transfer listing fee to platform
        pendingWithdrawals[owner()] += msg.value;

        emit ItemListed(itemId, msg.sender, price, title);
    }

    /**
     * @notice Purchase a listed item
     * @dev Uses pull-over-push pattern to prevent reentrancy
     * @param itemId ID of the item to purchase
     */
    function purchaseItem(uint256 itemId)
        external
        payable
        whenNotPaused
        nonReentrant
        itemExists(itemId)
        isListed(itemId)
    {
        Item storage item = items[itemId];

        require(msg.sender != item.seller, "Seller cannot buy own item");
        require(msg.value == item.price, "Incorrect payment amount");

        // Calculate platform fee (2.5%)
        uint256 platformFee = item.price.mul(platformFeePercent).div(10000);
        uint256 sellerProceeds = item.price.sub(platformFee);

        // Update state BEFORE external calls (Checks-Effects-Interactions)
        item.status = ItemStatus.Sold;
        item.buyer = msg.sender;

        // Use pull pattern: store amounts for withdrawal
        pendingWithdrawals[item.seller] += sellerProceeds;
        pendingWithdrawals[owner()] += platformFee;

        emit ItemSold(itemId, item.seller, msg.sender, item.price);
    }

    /**
     * @notice Cancel a listing and reclaim it
     */
    function cancelListing(uint256 itemId)
        external
        itemExists(itemId)
        onlySeller(itemId)
        isListed(itemId)
    {
        items[itemId].status = ItemStatus.Cancelled;
        emit ItemCancelled(itemId, msg.sender);
    }

    /**
     * @notice Withdraw accumulated proceeds (pull pattern)
     * @dev Safer than push: prevents reentrancy and failed transfer issues
     */
    function withdraw() external nonReentrant {
        uint256 amount = pendingWithdrawals[msg.sender];
        require(amount > 0, "Nothing to withdraw");

        // Zero out balance BEFORE sending (prevent reentrancy)
        pendingWithdrawals[msg.sender] = 0;

        (bool success, ) = payable(msg.sender).call{value: amount}("");
        require(success, "Transfer failed");
    }

    // ─── View Functions (free to call) ────────────────────────
    function getItem(uint256 itemId) external view returns (Item memory) {
        return items[itemId];
    }

    function getSellerItems(address seller) external view returns (uint256[] memory) {
        return sellerItems[seller];
    }

    function getTotalItems() external view returns (uint256) {
        return _itemIdCounter;
    }

    // ─── Admin Functions ──────────────────────────────────────
    function setListingFee(uint256 newFee) external onlyOwner {
        emit ListingFeeUpdated(listingFee, newFee);
        listingFee = newFee;
    }

    function pause() external onlyOwner { _pause(); }
    function unpause() external onlyOwner { _unpause(); }

    // ─── Receive ETH ──────────────────────────────────────────
    receive() external payable {
        pendingWithdrawals[owner()] += msg.value;
    }
}
```

---

## 5. Smart Contract Security

### Theory

Smart contracts are immutable once deployed (unless upgradeable patterns are used). A bug can result in irreversible loss of funds. The stakes are extremely high — over $3 billion was stolen from smart contracts in 2022 alone.

**Top Smart Contract Vulnerabilities:**

**1. Reentrancy (The DAO Hack — $60M)**
An attacker's contract calls back into the victim contract before the first execution finishes.

**2. Integer Overflow/Underflow** (pre-Solidity 0.8)
`uint8(255) + 1 = 0`. Fixed in Solidity 0.8+ with automatic checks.

**3. Access Control Failures**
Missing `onlyOwner` on critical functions. The Parity wallet hack ($30M).

**4. Front-Running**
Miners/validators see pending transactions and insert their own ahead of them.

**5. Timestamp Manipulation**
`block.timestamp` can be manipulated slightly by validators. Never use for randomness.

**6. Denial of Service (DoS)**
Contract becomes unusable — e.g., loop over unbounded array, or pushing ETH to a contract that rejects it.

**7. Signature Replay**
Reusing a valid signature in a different context.

**8. Flash Loan Attacks**
Borrow massive amounts, manipulate prices/state in one transaction, repay.

### Code Example — Common Vulnerabilities & Fixes

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// ──────────────────────────────────────────────────────────────
// 1. REENTRANCY — Vulnerable vs Safe
// ──────────────────────────────────────────────────────────────

// ❌ VULNERABLE — Classic reentrancy
contract VulnerableBank {
    mapping(address => uint256) public balances;

    function deposit() public payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() public {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "No balance");

        // BUG: External call BEFORE state update
        // Attacker's fallback can call withdraw() again before balance is zeroed
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");

        balances[msg.sender] = 0;  // Too late!
    }
}

// ✅ SAFE — Checks-Effects-Interactions + ReentrancyGuard
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract SafeBank is ReentrancyGuard {
    mapping(address => uint256) public balances;

    function deposit() public payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() public nonReentrant {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "No balance");

        // CEI Pattern:
        // 1. Checks (require statements above)
        // 2. Effects (state changes FIRST)
        balances[msg.sender] = 0;

        // 3. Interactions (external calls LAST)
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");
    }
}

// ──────────────────────────────────────────────────────────────
// 2. ACCESS CONTROL
// ──────────────────────────────────────────────────────────────

// ❌ VULNERABLE
contract VulnerableVault {
    address public owner;
    constructor() { owner = msg.sender; }

    // BUG: Anyone can call this!
    function drainFunds(address to) public {
        payable(to).transfer(address(this).balance);
    }
}

// ✅ SAFE — Role-based access control
import "@openzeppelin/contracts/access/AccessControl.sol";

contract SecureVault is AccessControl {
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    bytes32 public constant WITHDRAWER_ROLE = keccak256("WITHDRAWER_ROLE");

    constructor() {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(ADMIN_ROLE, msg.sender);
    }

    function withdraw(address to, uint256 amount) external onlyRole(WITHDRAWER_ROLE) {
        require(amount <= address(this).balance, "Insufficient balance");
        payable(to).transfer(amount);
    }
}

// ──────────────────────────────────────────────────────────────
// 3. SIGNATURE REPLAY ATTACK — Prevention
// ──────────────────────────────────────────────────────────────

contract SignatureProtected {
    mapping(bytes32 => bool) public usedSignatures;
    uint256 public chainId;

    constructor() {
        chainId = block.chainid;
    }

    function executeWithSignature(
        address to,
        uint256 amount,
        uint256 nonce,
        uint256 deadline,
        bytes calldata signature
    ) external {
        // Check deadline (prevent old signatures being used)
        require(block.timestamp <= deadline, "Signature expired");

        // Include chainId to prevent cross-chain replay
        bytes32 messageHash = keccak256(abi.encodePacked(
            to, amount, nonce, deadline, chainId, address(this)
        ));

        bytes32 ethSignedHash = keccak256(abi.encodePacked(
            "\x19Ethereum Signed Message:\n32",
            messageHash
        ));

        // Mark signature as used BEFORE external calls
        require(!usedSignatures[ethSignedHash], "Signature already used");
        usedSignatures[ethSignedHash] = true;

        address signer = recoverSigner(ethSignedHash, signature);
        require(signer == owner(), "Invalid signature");

        // Execute action...
    }

    function recoverSigner(bytes32 hash, bytes memory sig) internal pure returns (address) {
        (bytes32 r, bytes32 s, uint8 v) = splitSignature(sig);
        return ecrecover(hash, v, r, s);
    }

    function splitSignature(bytes memory sig) internal pure returns (bytes32 r, bytes32 s, uint8 v) {
        require(sig.length == 65, "Invalid signature length");
        assembly {
            r := mload(add(sig, 32))
            s := mload(add(sig, 64))
            v := byte(0, mload(add(sig, 96)))
        }
    }
}
```

---

## 6. Hardhat Development Environment

### Theory

**Hardhat** is the industry-standard Ethereum development environment. It provides:
- Local Ethereum network (Hardhat Network) for testing
- Script runner for deployments
- Plugin ecosystem (Etherscan verification, gas reports, etc.)
- Built-in `console.log` for Solidity debugging
- TypeScript support
- Forking mainnet for realistic testing

### Code Example — Hardhat Setup & Configuration

```bash
# Initialize a Hardhat project
mkdir my-dapp && cd my-dapp
npm init -y
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox
npx hardhat init
```

```javascript
// hardhat.config.js — Complete production configuration
require("@nomicfoundation/hardhat-toolbox");
require("@openzeppelin/hardhat-upgrades");
require("hardhat-gas-reporter");
require("hardhat-contract-sizer");
require("dotenv").config();

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  solidity: {
    version: "0.8.20",
    settings: {
      optimizer: {
        enabled: true,
        runs: 200,          // 200 = optimize for deployment cost
                            // Higher = optimize for repeated calls
      },
      viaIR: true,          // Enable IR optimizer for complex contracts
    },
  },

  networks: {
    // Local development network
    hardhat: {
      chainId: 31337,
      // Fork mainnet for realistic DeFi testing
      forking: {
        url: `https://eth-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`,
        blockNumber: 18500000,  // Pin block for deterministic tests
        enabled: process.env.FORK_MAINNET === 'true',
      },
      accounts: {
        count: 20,
        accountsBalance: "10000000000000000000000",  // 10,000 ETH per account
      },
    },

    // Test networks
    sepolia: {
      url: `https://eth-sepolia.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`,
      accounts: [process.env.DEPLOYER_PRIVATE_KEY],
      chainId: 11155111,
    },

    // Mainnet
    mainnet: {
      url: `https://eth-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`,
      accounts: [process.env.DEPLOYER_PRIVATE_KEY],
      chainId: 1,
      gasPrice: "auto",
    },

    // Layer 2 networks
    polygon: {
      url: `https://polygon-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`,
      accounts: [process.env.DEPLOYER_PRIVATE_KEY],
      chainId: 137,
    },

    arbitrum: {
      url: `https://arb-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`,
      accounts: [process.env.DEPLOYER_PRIVATE_KEY],
      chainId: 42161,
    },
  },

  etherscan: {
    apiKey: {
      mainnet: process.env.ETHERSCAN_KEY,
      sepolia: process.env.ETHERSCAN_KEY,
      polygon: process.env.POLYGONSCAN_KEY,
      arbitrumOne: process.env.ARBISCAN_KEY,
    },
  },

  gasReporter: {
    enabled: process.env.REPORT_GAS === 'true',
    currency: 'USD',
    coinmarketcap: process.env.CMC_API_KEY,
    outputFile: 'gas-report.txt',
    noColors: true,
  },

  contractSizer: {
    alphaSort: true,
    runOnCompile: true,
    disambiguatePaths: false,
  },

  paths: {
    sources: "./contracts",
    tests: "./test",
    cache: "./cache",
    artifacts: "./artifacts",
  },
};
```

```javascript
// scripts/deploy.js — Production deployment script
const { ethers, upgrades, run } = require("hardhat");

async function main() {
  const [deployer] = await ethers.getSigners();
  const network = await ethers.provider.getNetwork();

  console.log("Network:", network.name, `(${network.chainId})`);
  console.log("Deployer:", deployer.address);
  console.log("Balance:", ethers.formatEther(await ethers.provider.getBalance(deployer.address)), "ETH");

  // Deploy contract
  const Marketplace = await ethers.getContractFactory("DecentralizedMarketplace");

  console.log("\nDeploying DecentralizedMarketplace...");
  const marketplace = await Marketplace.deploy();
  await marketplace.waitForDeployment();

  const address = await marketplace.getAddress();
  console.log("✅ Deployed to:", address);
  console.log("Transaction:", marketplace.deploymentTransaction().hash);

  // Wait for confirmations before verifying
  console.log("\nWaiting for 5 block confirmations...");
  await marketplace.deploymentTransaction().wait(5);

  // Verify on Etherscan
  if (network.name !== "hardhat" && network.name !== "localhost") {
    console.log("\nVerifying on Etherscan...");
    try {
      await run("verify:verify", {
        address: address,
        constructorArguments: [],
      });
      console.log("✅ Verified on Etherscan");
    } catch (err) {
      if (err.message.includes("Already Verified")) {
        console.log("✅ Already verified");
      } else {
        console.error("Verification failed:", err.message);
      }
    }
  }

  // Save deployment info
  const deploymentInfo = {
    network: network.name,
    chainId: network.chainId.toString(),
    contractAddress: address,
    deployer: deployer.address,
    deploymentTx: marketplace.deploymentTransaction().hash,
    timestamp: new Date().toISOString(),
    blockNumber: (await ethers.provider.getBlockNumber()).toString(),
  };

  const fs = require("fs");
  const deploymentsDir = "./deployments";
  if (!fs.existsSync(deploymentsDir)) fs.mkdirSync(deploymentsDir);

  fs.writeFileSync(
    `${deploymentsDir}/${network.name}.json`,
    JSON.stringify(deploymentInfo, null, 2)
  );

  console.log("\nDeployment info saved to:", `${deploymentsDir}/${network.name}.json`);
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

---

## 7. Testing Smart Contracts

### Theory

Smart contract testing is non-negotiable. Unlike traditional software, bugs cannot be patched after deployment (without upgradeable patterns), and the financial consequences are severe.

**Testing Levels:**
- **Unit tests**: Test individual functions in isolation
- **Integration tests**: Test contract interactions
- **Fork tests**: Test against real mainnet state (DeFi protocols, real tokens)
- **Fuzzing**: Generate random inputs to find edge cases
- **Formal verification**: Mathematically prove correctness (Certora, Halmos)

**Test Coverage Target**: 100% for any production contract handling value.

### Code Example — Comprehensive Contract Tests with Hardhat/Chai

```javascript
// test/Marketplace.test.js
const { expect } = require("chai");
const { ethers } = require("hardhat");
const { loadFixture, time } = require("@nomicfoundation/hardhat-network-helpers");

describe("DecentralizedMarketplace", function () {
  // ─── Fixture (deploy once, snapshot, reuse per test) ──────
  async function deployMarketplaceFixture() {
    const [owner, seller, buyer, attacker] = await ethers.getSigners();

    const Marketplace = await ethers.getContractFactory("DecentralizedMarketplace");
    const marketplace = await Marketplace.deploy();
    await marketplace.waitForDeployment();

    const LISTING_FEE = await marketplace.listingFee();
    const ITEM_PRICE = ethers.parseEther("1.0");

    // Helper to list an item
    async function listItem(signer = seller) {
      return marketplace.connect(signer).listItem(
        "Test Item",
        "A test description",
        "QmTestIPFSHash",
        ITEM_PRICE,
        { value: LISTING_FEE }
      );
    }

    return { marketplace, owner, seller, buyer, attacker, LISTING_FEE, ITEM_PRICE, listItem };
  }

  // ─── Deployment Tests ──────────────────────────────────────
  describe("Deployment", function () {
    it("Should set the correct owner", async function () {
      const { marketplace, owner } = await loadFixture(deployMarketplaceFixture);
      expect(await marketplace.owner()).to.equal(owner.address);
    });

    it("Should set default listing fee to 0.01 ETH", async function () {
      const { marketplace } = await loadFixture(deployMarketplaceFixture);
      expect(await marketplace.listingFee()).to.equal(ethers.parseEther("0.01"));
    });
  });

  // ─── Listing Tests ─────────────────────────────────────────
  describe("listItem()", function () {
    it("Should successfully list an item", async function () {
      const { marketplace, seller, LISTING_FEE, ITEM_PRICE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      await expect(listItem())
        .to.emit(marketplace, "ItemListed")
        .withArgs(1, seller.address, ITEM_PRICE, "Test Item");

      const item = await marketplace.getItem(1);
      expect(item.seller).to.equal(seller.address);
      expect(item.price).to.equal(ITEM_PRICE);
      expect(item.status).to.equal(0); // ItemStatus.Listed
    });

    it("Should revert with incorrect listing fee", async function () {
      const { marketplace, seller, ITEM_PRICE } = await loadFixture(deployMarketplaceFixture);

      await expect(
        marketplace.connect(seller).listItem("Item", "Desc", "Hash", ITEM_PRICE, {
          value: ethers.parseEther("0.001"), // Wrong fee
        })
      ).to.be.revertedWith("Incorrect listing fee");
    });

    it("Should revert with zero price", async function () {
      const { marketplace, seller, LISTING_FEE } = await loadFixture(deployMarketplaceFixture);

      await expect(
        marketplace.connect(seller).listItem("Item", "Desc", "Hash", 0, {
          value: LISTING_FEE,
        })
      ).to.be.revertedWith("Price must be greater than zero");
    });

    it("Should track platform listing fee proceeds", async function () {
      const { marketplace, owner, LISTING_FEE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      await listItem();
      expect(await marketplace.pendingWithdrawals(owner.address)).to.equal(LISTING_FEE);
    });
  });

  // ─── Purchase Tests ────────────────────────────────────────
  describe("purchaseItem()", function () {
    it("Should complete a purchase and update state", async function () {
      const { marketplace, seller, buyer, ITEM_PRICE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      await listItem();

      await expect(
        marketplace.connect(buyer).purchaseItem(1, { value: ITEM_PRICE })
      )
        .to.emit(marketplace, "ItemSold")
        .withArgs(1, seller.address, buyer.address, ITEM_PRICE);

      const item = await marketplace.getItem(1);
      expect(item.status).to.equal(1); // ItemStatus.Sold
      expect(item.buyer).to.equal(buyer.address);
    });

    it("Should correctly calculate platform fee and seller proceeds", async function () {
      const { marketplace, owner, seller, buyer, ITEM_PRICE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      await listItem();
      await marketplace.connect(buyer).purchaseItem(1, { value: ITEM_PRICE });

      const platformFee = (ITEM_PRICE * 250n) / 10000n;  // 2.5%
      const sellerProceeds = ITEM_PRICE - platformFee;

      // Owner gets listing fee + platform fee
      const LISTING_FEE = await marketplace.listingFee();
      expect(await marketplace.pendingWithdrawals(owner.address))
        .to.equal(LISTING_FEE + platformFee);

      expect(await marketplace.pendingWithdrawals(seller.address))
        .to.equal(sellerProceeds);
    });

    it("Should revert if seller tries to buy own item", async function () {
      const { marketplace, seller, ITEM_PRICE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      await listItem();

      await expect(
        marketplace.connect(seller).purchaseItem(1, { value: ITEM_PRICE })
      ).to.be.revertedWith("Seller cannot buy own item");
    });
  });

  // ─── Reentrancy Attack Test ────────────────────────────────
  describe("Security", function () {
    it("Should prevent reentrancy attacks on withdraw", async function () {
      const { marketplace, seller, buyer, ITEM_PRICE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      // Deploy attacker contract
      const Attacker = await ethers.getContractFactory("ReentrancyAttacker");
      const attacker = await Attacker.deploy(await marketplace.getAddress());

      await listItem();
      await marketplace.connect(buyer).purchaseItem(1, { value: ITEM_PRICE });

      // Fund attacker with some proceeds first
      // Attempt reentrancy attack should fail
      await expect(attacker.attack()).to.be.reverted;
    });
  });

  // ─── Withdrawal Tests ──────────────────────────────────────
  describe("withdraw()", function () {
    it("Should allow seller to withdraw proceeds", async function () {
      const { marketplace, seller, buyer, ITEM_PRICE, listItem } =
        await loadFixture(deployMarketplaceFixture);

      await listItem();
      await marketplace.connect(buyer).purchaseItem(1, { value: ITEM_PRICE });

      const platformFee = (ITEM_PRICE * 250n) / 10000n;
      const expectedProceeds = ITEM_PRICE - platformFee;

      await expect(marketplace.connect(seller).withdraw()).to.changeEtherBalance(
        seller,
        expectedProceeds
      );

      expect(await marketplace.pendingWithdrawals(seller.address)).to.equal(0);
    });

    it("Should revert if nothing to withdraw", async function () {
      const { marketplace, attacker } = await loadFixture(deployMarketplaceFixture);
      await expect(marketplace.connect(attacker).withdraw()).to.be.revertedWith(
        "Nothing to withdraw"
      );
    });
  });

  // ─── Gas Usage Tests ──────────────────────────────────────
  describe("Gas Usage", function () {
    it("Should use reasonable gas for listItem", async function () {
      const { marketplace, seller, LISTING_FEE, ITEM_PRICE } =
        await loadFixture(deployMarketplaceFixture);

      const tx = await marketplace.connect(seller).listItem(
        "Test", "Desc", "Hash", ITEM_PRICE, { value: LISTING_FEE }
      );
      const receipt = await tx.wait();
      console.log("    listItem gas used:", receipt.gasUsed.toString());
      expect(receipt.gasUsed).to.be.lessThan(200000n);
    });
  });
});
```

---

## 8. Smart Contract Deployment & Upgrades

### Theory

**Upgradeable Contracts** solve the immutability problem using the **Proxy Pattern**:
- Users interact with a **Proxy** contract (fixed address)
- Proxy delegates all calls to an **Implementation** contract (logic)
- To upgrade: deploy a new Implementation and point the Proxy to it
- Storage stays in the Proxy; logic is in the Implementation

**Proxy Patterns:**
- **Transparent Proxy (TPP)**: Admin calls go to proxy, user calls delegate. Simple but more gas.
- **UUPS (Universal Upgradeable Proxy Standard)**: Upgrade logic in implementation. More gas-efficient.
- **Diamond Proxy (EIP-2535)**: Multiple implementations (facets). For very complex contracts.

**Storage Collision Risk**: If new implementation changes storage layout, data corruption occurs. Use OpenZeppelin's storage gap pattern.

### Code Example — UUPS Upgradeable Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";

/**
 * @title UpgradeableVault V1
 * @dev UUPS upgradeable contract — no constructor, uses initialize()
 */
contract VaultV1 is
    Initializable,
    OwnableUpgradeable,
    ReentrancyGuardUpgradeable,
    UUPSUpgradeable
{
    // ─── Storage Layout ─────────────────────────────────────
    // CRITICAL: Never change order or type of existing variables in upgrades!
    mapping(address => uint256) public balances;
    uint256 public totalDeposits;

    // Reserve storage slots for future versions to add variables safely
    // This prevents storage collisions in upgrades
    uint256[50] private __gap;

    // ─── Events ─────────────────────────────────────────────
    event Deposited(address indexed user, uint256 amount);
    event Withdrawn(address indexed user, uint256 amount);

    // ─── Initialize (replaces constructor for upgradeable contracts) ─
    function initialize(address initialOwner) public initializer {
        __Ownable_init(initialOwner);
        __ReentrancyGuard_init();
        __UUPSUpgradeable_init();
    }

    function deposit() external payable {
        require(msg.value > 0, "Must deposit > 0");
        balances[msg.sender] += msg.value;
        totalDeposits += msg.value;
        emit Deposited(msg.sender, msg.value);
    }

    function withdraw(uint256 amount) external nonReentrant {
        require(balances[msg.sender] >= amount, "Insufficient balance");
        balances[msg.sender] -= amount;
        totalDeposits -= amount;

        (bool success, ) = payable(msg.sender).call{value: amount}("");
        require(success, "Transfer failed");
        emit Withdrawn(msg.sender, amount);
    }

    function version() external pure returns (string memory) {
        return "1.0.0";
    }

    // ─── Required by UUPS ───────────────────────────────────
    function _authorizeUpgrade(address newImplementation)
        internal
        override
        onlyOwner
    {}
}
```

```javascript
// scripts/deploy-upgradeable.js
const { ethers, upgrades } = require("hardhat");

async function main() {
  const [deployer] = await ethers.getSigners();

  // Deploy V1 with proxy
  const VaultV1 = await ethers.getContractFactory("VaultV1");
  const vault = await upgrades.deployProxy(VaultV1, [deployer.address], {
    kind: "uups",
    initializer: "initialize",
  });

  await vault.waitForDeployment();
  const proxyAddress = await vault.getAddress();
  console.log("Proxy deployed to:", proxyAddress);
  console.log("Implementation:", await upgrades.erc1967.getImplementationAddress(proxyAddress));
}

// scripts/upgrade.js — Upgrade to V2
async function upgrade() {
  const proxyAddress = "0xYourProxyAddress";

  const VaultV2 = await ethers.getContractFactory("VaultV2");

  console.log("Upgrading to V2...");
  const upgraded = await upgrades.upgradeProxy(proxyAddress, VaultV2, {
    kind: "uups",
  });

  console.log("Upgraded! New implementation:",
    await upgrades.erc1967.getImplementationAddress(proxyAddress)
  );
}
```

---

## 9. Web3.js & Ethers.js

### Theory

**Ethers.js** and **Web3.js** are the two primary JavaScript libraries for interacting with Ethereum. **Ethers.js** is now the industry standard for new projects:
- Smaller bundle size (77KB vs 590KB)
- Better TypeScript support
- Cleaner API design
- ENS support built-in
- Actively maintained

**Key Ethers.js Concepts:**
- **Provider**: Read-only connection to the blockchain
- **Signer**: Provider + private key (can send transactions)
- **Contract**: ABI + address + provider/signer = full contract interaction
- **ABI (Application Binary Interface)**: JSON definition of contract functions and events

### Code Example — Ethers.js Contract Interactions

```javascript
const { ethers } = require('ethers');

// ─── Contract Interaction ──────────────────────────────────────
const ERC20_ABI = [
  "function name() view returns (string)",
  "function symbol() view returns (string)",
  "function decimals() view returns (uint8)",
  "function totalSupply() view returns (uint256)",
  "function balanceOf(address) view returns (uint256)",
  "function transfer(address to, uint256 amount) returns (bool)",
  "function approve(address spender, uint256 amount) returns (bool)",
  "function allowance(address owner, address spender) view returns (uint256)",
  "event Transfer(address indexed from, address indexed to, uint256 value)",
  "event Approval(address indexed owner, address indexed spender, uint256 value)",
];

async function interactWithERC20(tokenAddress, userAddress) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);

  // Read-only contract instance
  const token = new ethers.Contract(tokenAddress, ERC20_ABI, provider);

  // Call view functions (no gas, instant)
  const [name, symbol, decimals, totalSupply, balance] = await Promise.all([
    token.name(),
    token.symbol(),
    token.decimals(),
    token.totalSupply(),
    token.balanceOf(userAddress),
  ]);

  console.log(`Token: ${name} (${symbol})`);
  console.log(`Total Supply: ${ethers.formatUnits(totalSupply, decimals)} ${symbol}`);
  console.log(`Balance: ${ethers.formatUnits(balance, decimals)} ${symbol}`);
}

// ─── Send ERC20 Transaction ────────────────────────────────────
async function transferTokens(tokenAddress, toAddress, amount, privateKey) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
  const wallet = new ethers.Wallet(privateKey, provider);

  // Write contract instance (with signer)
  const token = new ethers.Contract(tokenAddress, ERC20_ABI, wallet);

  const decimals = await token.decimals();
  const amountWei = ethers.parseUnits(amount.toString(), decimals);

  // Estimate gas first
  const gasEstimate = await token.transfer.estimateGas(toAddress, amountWei);
  console.log('Estimated gas:', gasEstimate.toString());

  // Send transaction
  const tx = await token.transfer(toAddress, amountWei, {
    gasLimit: gasEstimate * 120n / 100n,  // Add 20% buffer
  });

  console.log('TX hash:', tx.hash);
  const receipt = await tx.wait();
  console.log('Confirmed in block:', receipt.blockNumber);

  return receipt;
}

// ─── Event Listening & Filtering ──────────────────────────────
async function listenToTransfers(tokenAddress) {
  const provider = new ethers.WebSocketProvider(process.env.WSS_URL);
  const token = new ethers.Contract(tokenAddress, ERC20_ABI, provider);

  console.log('Watching for Transfer events...');

  // Listen for all transfers
  token.on("Transfer", (from, to, value, event) => {
    const decimals = 18;
    console.log(`Transfer: ${from} → ${to}: ${ethers.formatUnits(value, decimals)}`);
    console.log('Block:', event.log.blockNumber);
  });

  // Query past events
  const filter = token.filters.Transfer(null, '0xTargetAddress');
  const events = await token.queryFilter(filter, -1000);  // Last 1000 blocks
  console.log(`Found ${events.length} incoming transfers`);

  for (const event of events) {
    console.log(`Block ${event.blockNumber}: ${ethers.formatEther(event.args.value)} tokens`);
  }
}

// ─── Multicall — Batch multiple reads into one RPC call ────────
async function multicallBalances(tokenAddress, addresses) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
  const token = new ethers.Contract(tokenAddress, ERC20_ABI, provider);

  // ethers v6 — batch calls
  const balances = await Promise.all(
    addresses.map(addr => token.balanceOf(addr))
  );

  return addresses.reduce((acc, addr, i) => {
    acc[addr] = ethers.formatEther(balances[i]);
    return acc;
  }, {});
}
```

---

## 10. Wallets & Key Management

### Theory

In Web3, your wallet = your identity + your funds. Unlike Web2 where you recover passwords via email, if you lose your private key, you permanently lose access.

**Wallet Types:**

| Type | Security | Convenience | Best For |
|------|----------|-------------|---------|
| **Hardware wallet** (Ledger, Trezor) | Highest | Low | Large amounts |
| **Smart contract wallet** (Safe, AA) | High | Medium | Teams, protocols |
| **Browser extension** (MetaMask) | Medium | High | dApp interaction |
| **Mobile wallet** (Rainbow, Coinbase) | Medium | High | Daily use |
| **Hot wallet** (server-side) | Lower | Highest | Automated scripts |

**HD Wallets (BIP-39/44)**:
- One 12/24-word mnemonic generates a tree of unlimited private keys
- `m/44'/60'/0'/0/0` = first Ethereum account
- Enables wallet backup with just the seed phrase

**Account Abstraction (ERC-4337)**:
The next evolution — smart contract wallets that support:
- Social recovery (recover wallet without seed phrase)
- Paying gas in ERC-20 tokens (not just ETH)
- Batch transactions
- Session keys (temporary permissions)

### Code Example — Wallet Management

```javascript
const { ethers } = require('ethers');

// ─── HD Wallet from Mnemonic ───────────────────────────────────
function createWalletFromMnemonic(mnemonic) {
  // Validate mnemonic
  if (!ethers.Mnemonic.isValidMnemonic(mnemonic)) {
    throw new Error('Invalid mnemonic phrase');
  }

  const hdNode = ethers.HDNodeWallet.fromMnemonic(
    ethers.Mnemonic.fromPhrase(mnemonic)
  );

  // Derive first 5 accounts (BIP-44 path for Ethereum)
  const accounts = [];
  for (let i = 0; i < 5; i++) {
    const wallet = hdNode.derivePath(`m/44'/60'/0'/0/${i}`);
    accounts.push({
      index: i,
      address: wallet.address,
      privateKey: wallet.privateKey,
      path: `m/44'/60'/0'/0/${i}`,
    });
  }

  return accounts;
}

// ─── Encrypted Keystore ────────────────────────────────────────
// Store private key encrypted at rest
async function encryptWallet(privateKey, password) {
  const wallet = new ethers.Wallet(privateKey);

  // Encrypt wallet to JSON keystore (industry standard format)
  const encryptedJson = await wallet.encrypt(password, {
    scrypt: { N: 131072 }  // Higher N = more secure but slower
  });

  return encryptedJson;  // Store this JSON, not the raw private key
}

async function decryptWallet(encryptedJson, password) {
  return ethers.Wallet.fromEncryptedJson(encryptedJson, password);
}

// ─── MetaMask Integration (Frontend) ──────────────────────────
class WalletManager {
  constructor() {
    this.provider = null;
    this.signer = null;
    this.address = null;
    this.chainId = null;
  }

  async connect() {
    if (!window.ethereum) {
      throw new Error('No Web3 wallet found. Install MetaMask.');
    }

    // Request access
    this.provider = new ethers.BrowserProvider(window.ethereum);
    await this.provider.send("eth_requestAccounts", []);

    this.signer = await this.provider.getSigner();
    this.address = await this.signer.getAddress();
    this.chainId = (await this.provider.getNetwork()).chainId;

    // Listen for account/chain changes
    window.ethereum.on('accountsChanged', this.handleAccountsChanged.bind(this));
    window.ethereum.on('chainChanged', () => window.location.reload());

    return { address: this.address, chainId: this.chainId };
  }

  async switchNetwork(targetChainId) {
    const chainIdHex = '0x' + targetChainId.toString(16);

    try {
      await window.ethereum.request({
        method: 'wallet_switchEthereumChain',
        params: [{ chainId: chainIdHex }],
      });
    } catch (err) {
      // Chain not added to wallet — add it
      if (err.code === 4902) {
        await this.addNetwork(targetChainId);
      } else {
        throw err;
      }
    }
  }

  async addNetwork(chainId) {
    const networks = {
      137: {
        chainName: 'Polygon Mainnet',
        nativeCurrency: { name: 'MATIC', symbol: 'MATIC', decimals: 18 },
        rpcUrls: ['https://polygon-rpc.com/'],
        blockExplorerUrls: ['https://polygonscan.com/'],
      },
      42161: {
        chainName: 'Arbitrum One',
        nativeCurrency: { name: 'Ether', symbol: 'ETH', decimals: 18 },
        rpcUrls: ['https://arb1.arbitrum.io/rpc'],
        blockExplorerUrls: ['https://arbiscan.io/'],
      },
    };

    await window.ethereum.request({
      method: 'wallet_addEthereumChain',
      params: [{ chainId: '0x' + chainId.toString(16), ...networks[chainId] }],
    });
  }

  handleAccountsChanged(accounts) {
    if (accounts.length === 0) {
      this.address = null;
      this.signer = null;
      // User disconnected
    } else {
      this.address = accounts[0];
      // Update UI
    }
  }

  async signMessage(message) {
    if (!this.signer) throw new Error('Wallet not connected');
    return this.signer.signMessage(message);
  }
}
```

---

## 11. ERC Token Standards

### Theory

**ERC (Ethereum Request for Comments)** standards define interfaces that contracts implement, enabling interoperability between protocols.

| Standard | Name | Use Case |
|----------|------|---------|
| **ERC-20** | Fungible Token | Currencies, governance tokens, DeFi |
| **ERC-721** | Non-Fungible Token | NFTs, unique assets |
| **ERC-1155** | Multi Token | Game items (both fungible and NFT) |
| **ERC-4626** | Tokenized Vault | DeFi yield vaults |
| **ERC-2612** | Permit (gasless approval) | Off-chain approvals |
| **ERC-4337** | Account Abstraction | Smart wallets |

### Code Example — ERC-20 Token with OpenZeppelin

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Burnable.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Permit.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Votes.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title GovernanceToken
 * @notice ERC-20 with voting, permit (gasless approval), and burn
 * @dev Standard governance token for DAO
 */
contract GovernanceToken is ERC20, ERC20Burnable, ERC20Permit, ERC20Votes, Ownable {
    uint256 public constant MAX_SUPPLY = 100_000_000 * 10**18;  // 100M tokens

    constructor(address initialOwner)
        ERC20("MyDAO Token", "MDAO")
        ERC20Permit("MyDAO Token")
        Ownable(initialOwner)
    {
        // Mint initial supply to owner (distribute via vesting, airdrop, etc.)
        _mint(initialOwner, 10_000_000 * 10**18);  // 10M initially
    }

    function mint(address to, uint256 amount) external onlyOwner {
        require(totalSupply() + amount <= MAX_SUPPLY, "Exceeds max supply");
        _mint(to, amount);
    }

    // ─── Required overrides ───────────────────────────────────
    function _update(address from, address to, uint256 value)
        internal
        override(ERC20, ERC20Votes)
    {
        super._update(from, to, value);
    }

    function nonces(address owner)
        public
        view
        override(ERC20Permit, Nonces)
        returns (uint256)
    {
        return super.nonces(owner);
    }
}
```

```javascript
// Using ERC-2612 Permit (gasless approvals — user signs, relayer pays gas)
async function permitAndTransferFrom(tokenAddress, ownerWallet, spenderAddress, amount) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
  const token = new ethers.Contract(tokenAddress, [
    "function permit(address owner, address spender, uint256 value, uint256 deadline, uint8 v, bytes32 r, bytes32 s)",
    "function nonces(address owner) view returns (uint256)",
    "function DOMAIN_SEPARATOR() view returns (bytes32)",
    "function name() view returns (string)",
  ], provider);

  const deadline = Math.floor(Date.now() / 1000) + 3600;  // 1 hour
  const nonce = await token.nonces(ownerWallet.address);
  const tokenName = await token.name();
  const chainId = (await provider.getNetwork()).chainId;

  // EIP-712 typed data signing
  const domain = {
    name: tokenName,
    version: '1',
    chainId,
    verifyingContract: tokenAddress,
  };

  const types = {
    Permit: [
      { name: 'owner', type: 'address' },
      { name: 'spender', type: 'address' },
      { name: 'value', type: 'uint256' },
      { name: 'nonce', type: 'uint256' },
      { name: 'deadline', type: 'uint256' },
    ],
  };

  const value = {
    owner: ownerWallet.address,
    spender: spenderAddress,
    value: amount,
    nonce,
    deadline,
  };

  // Owner signs off-chain (no gas)
  const signature = await ownerWallet.signTypedData(domain, types, value);
  const { v, r, s } = ethers.Signature.from(signature);

  // Return permit parameters — spender submits this transaction and pays gas
  return { owner: ownerWallet.address, spender: spenderAddress, value: amount, deadline, v, r, s };
}
```

---

## 12. DeFi — Decentralized Finance

### Theory

**DeFi** replaces traditional financial intermediaries (banks, exchanges, brokers) with smart contracts. Core DeFi primitives:

**DEX (Decentralized Exchange)**:
- **AMM (Automated Market Maker)**: Uniswap model. Liquidity pools instead of order books. Price = `x × y = k` (constant product formula).
- **Order Book DEX**: dYdX model. On-chain or off-chain order books.

**Lending Protocols**: Aave, Compound.
- Lenders supply assets and earn interest
- Borrowers post collateral and borrow (overcollateralized)
- Interest rates set algorithmically by supply/demand

**Yield Aggregators**: Yearn Finance.
- Automatically move funds between protocols to maximize yield

**Stablecoins**:
- Fiat-backed (USDC, USDT): Centralized
- Crypto-backed (DAI): Overcollateralized with ETH
- Algorithmic (FRAX): Partial collateral + algorithm

**Flash Loans**: Borrow millions with zero collateral — must return within same transaction. Used for arbitrage, liquidations, collateral swaps.

### Code Example — Interacting with Uniswap V3

```javascript
const { ethers } = require('ethers');

const UNISWAP_V3_ROUTER = '0xE592427A0AEce92De3Edee1F18E0157C05861564';
const QUOTER_ADDRESS = '0xb27308f9F90D607463bb33eA1BeBb41C27CE5AB6';

const ROUTER_ABI = [
  `function exactInputSingle(
    (address tokenIn, address tokenOut, uint24 fee, address recipient,
     uint256 deadline, uint256 amountIn, uint256 amountOutMinimum, uint160 sqrtPriceLimitX96)
  ) external payable returns (uint256 amountOut)`,
];

const QUOTER_ABI = [
  `function quoteExactInputSingle(
    address tokenIn, address tokenOut, uint24 fee, uint256 amountIn, uint160 sqrtPriceLimitX96
  ) external returns (uint256 amountOut)`,
];

const ERC20_ABI = [
  "function approve(address spender, uint256 amount) returns (bool)",
  "function allowance(address owner, address spender) view returns (uint256)",
];

// Tokens
const WETH = '0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2';
const USDC = '0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48';
const FEE_TIER = 3000;  // 0.3% fee tier (most liquid)

async function swapETHForUSDC(ethAmount, signer) {
  const provider = signer.provider;
  const quoter = new ethers.Contract(QUOTER_ADDRESS, QUOTER_ABI, provider);
  const router = new ethers.Contract(UNISWAP_V3_ROUTER, ROUTER_ABI, signer);

  const amountIn = ethers.parseEther(ethAmount.toString());

  // Get quote (simulation, no gas)
  const amountOutQuoted = await quoter.quoteExactInputSingle.staticCall(
    WETH, USDC, FEE_TIER, amountIn, 0
  );

  console.log(`Quote: ${ethAmount} ETH → ${ethers.formatUnits(amountOutQuoted, 6)} USDC`);

  // Apply 0.5% slippage tolerance
  const amountOutMin = amountOutQuoted * 995n / 1000n;

  const deadline = Math.floor(Date.now() / 1000) + 1800;  // 30 min

  const tx = await router.exactInputSingle(
    {
      tokenIn: WETH,
      tokenOut: USDC,
      fee: FEE_TIER,
      recipient: await signer.getAddress(),
      deadline,
      amountIn,
      amountOutMinimum: amountOutMin,
      sqrtPriceLimitX96: 0,
    },
    { value: amountIn }  // ETH sent as msg.value, wrapped to WETH by router
  );

  const receipt = await tx.wait();
  console.log('Swap completed! Gas used:', receipt.gasUsed.toString());
  return receipt;
}

// ─── Flash Loan Example (Aave V3) ─────────────────────────────
const AAVE_POOL_ABI = [
  `function flashLoanSimple(
    address receiverAddress, address asset, uint256 amount,
    bytes calldata params, uint16 referralCode
  ) external`,
];

// Your contract must implement IFlashLoanSimpleReceiver
const FLASH_LOAN_RECEIVER_SOLIDITY = `
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@aave/core-v3/contracts/flashloan/base/FlashLoanSimpleReceiverBase.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract FlashLoanArbitrage is FlashLoanSimpleReceiverBase {
    constructor(address poolAddressesProvider)
        FlashLoanSimpleReceiverBase(IPoolAddressesProvider(poolAddressesProvider))
    {}

    function executeOperation(
        address asset,
        uint256 amount,
        uint256 premium,       // Flash loan fee (0.05%)
        address initiator,
        bytes calldata params
    ) external override returns (bool) {
        // ── Your arbitrage logic here ────────────────────────
        // You have 'amount' of 'asset' available
        // Execute arbitrage: buy on DEX A, sell on DEX B

        // ── Repay loan + premium ─────────────────────────────
        uint256 amountOwed = amount + premium;
        IERC20(asset).approve(address(POOL), amountOwed);

        return true;
    }

    function initiateFlashLoan(address asset, uint256 amount) external {
        POOL.flashLoanSimple(
            address(this),
            asset,
            amount,
            "",   // params
            0     // referralCode
        );
    }
}
`;
```

---

## 13. NFTs — Non-Fungible Tokens

### Theory

**NFTs (ERC-721)** represent unique, indivisible assets on the blockchain:
- Each token has a unique `tokenId`
- Ownership is tracked on-chain
- Metadata (image, attributes) stored off-chain (IPFS) or on-chain
- Royalties enforced via ERC-2981

**NFT Metadata Standard:**
```json
{
  "name": "CoolNFT #1",
  "description": "The first CoolNFT",
  "image": "ipfs://QmHash.../1.png",
  "attributes": [
    { "trait_type": "Background", "value": "Blue" },
    { "trait_type": "Rarity", "value": "Legendary" },
    { "trait_type": "Level", "display_type": "number", "value": 5 }
  ]
}
```

**Generative NFT Collections**: 10,000 unique images generated by combining trait layers programmatically. Reveal mechanics hide metadata until mint is complete.

### Code Example — ERC-721 NFT Collection

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/token/ERC721/extensions/ERC721Enumerable.sol";
import "@openzeppelin/contracts/token/ERC721/extensions/ERC721Royalty.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/cryptography/MerkleProof.sol";

/**
 * @title CoolNFT
 * @notice 10,000 generative NFT collection with whitelist and reveal
 */
contract CoolNFT is ERC721Enumerable, ERC721Royalty, Ownable {
    uint256 public constant MAX_SUPPLY = 10_000;
    uint256 public constant MAX_PER_WALLET = 5;
    uint256 public mintPrice = 0.08 ether;
    uint256 public whitelistPrice = 0.06 ether;

    bool public publicSaleActive = false;
    bool public whitelistSaleActive = false;
    bool public revealed = false;

    string private _baseTokenURI;
    string public hiddenURI = "ipfs://QmHiddenURI/hidden.json";  // Pre-reveal

    bytes32 public merkleRoot;  // Whitelist merkle root

    mapping(address => uint256) public mintedPerWallet;
    mapping(address => bool) public whitelistClaimed;

    uint256 private _tokenIdCounter;

    constructor(address initialOwner)
        ERC721("CoolNFT", "COOL")
        Ownable(initialOwner)
    {
        // 5% royalty on all secondary sales (ERC-2981)
        _setDefaultRoyalty(initialOwner, 500);
    }

    // ─── Whitelist Mint ────────────────────────────────────────
    function whitelistMint(bytes32[] calldata proof, uint256 quantity)
        external
        payable
    {
        require(whitelistSaleActive, "Whitelist sale not active");
        require(!whitelistClaimed[msg.sender], "Already claimed whitelist");
        require(quantity <= 2, "Max 2 per whitelist address");
        require(msg.value == whitelistPrice * quantity, "Incorrect ETH");
        require(_tokenIdCounter + quantity <= MAX_SUPPLY, "Exceeds max supply");

        // Verify merkle proof
        bytes32 leaf = keccak256(abi.encodePacked(msg.sender));
        require(
            MerkleProof.verify(proof, merkleRoot, leaf),
            "Not on whitelist"
        );

        whitelistClaimed[msg.sender] = true;
        _mintBatch(msg.sender, quantity);
    }

    // ─── Public Mint ───────────────────────────────────────────
    function mint(uint256 quantity) external payable {
        require(publicSaleActive, "Public sale not active");
        require(quantity <= MAX_PER_WALLET, "Exceeds per-wallet limit");
        require(
            mintedPerWallet[msg.sender] + quantity <= MAX_PER_WALLET,
            "Exceeds per-wallet limit"
        );
        require(msg.value == mintPrice * quantity, "Incorrect ETH");
        require(_tokenIdCounter + quantity <= MAX_SUPPLY, "Exceeds max supply");

        mintedPerWallet[msg.sender] += quantity;
        _mintBatch(msg.sender, quantity);
    }

    // ─── Batch mint helper ─────────────────────────────────────
    function _mintBatch(address to, uint256 quantity) internal {
        for (uint256 i = 0; i < quantity; i++) {
            unchecked { _tokenIdCounter++; }
            _safeMint(to, _tokenIdCounter);
        }
    }

    // ─── Token URI (metadata) ──────────────────────────────────
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        require(_ownerOf(tokenId) != address(0), "Token does not exist");

        if (!revealed) {
            return hiddenURI;
        }

        return string(abi.encodePacked(_baseTokenURI, tokenId.toString(), ".json"));
    }

    // ─── Admin ────────────────────────────────────────────────
    function reveal(string calldata baseURI) external onlyOwner {
        revealed = true;
        _baseTokenURI = baseURI;
    }

    function setMerkleRoot(bytes32 root) external onlyOwner {
        merkleRoot = root;
    }

    function togglePublicSale() external onlyOwner {
        publicSaleActive = !publicSaleActive;
    }

    function toggleWhitelistSale() external onlyOwner {
        whitelistSaleActive = !whitelistSaleActive;
    }

    function withdraw() external onlyOwner {
        (bool success, ) = payable(owner()).call{value: address(this).balance}("");
        require(success, "Withdraw failed");
    }

    // ─── Owner reserve mint ────────────────────────────────────
    function ownerMint(address to, uint256 quantity) external onlyOwner {
        require(_tokenIdCounter + quantity <= MAX_SUPPLY, "Exceeds supply");
        _mintBatch(to, quantity);
    }

    // ─── Required overrides ────────────────────────────────────
    function supportsInterface(bytes4 interfaceId)
        public view override(ERC721Enumerable, ERC721Royalty) returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }

    function _update(address to, uint256 tokenId, address auth)
        internal override(ERC721, ERC721Enumerable) returns (address)
    {
        return super._update(to, tokenId, auth);
    }

    function _increaseBalance(address account, uint128 value)
        internal override(ERC721, ERC721Enumerable)
    {
        super._increaseBalance(account, value);
    }
}
```

---

## 14. Decentralized Storage (IPFS & Arweave)

### Theory

Smart contracts can't store large files on-chain (too expensive). Decentralized storage protocols solve this:

**IPFS (InterPlanetary File System)**:
- Content-addressed: files identified by hash of their content (CID)
- If content changes, the CID changes (no silent mutation)
- Data is persistent only while someone is "pinning" it
- Use Pinata, NFT.Storage, or run your own node

**Arweave**:
- Pay once, stored forever (proof of access consensus)
- Best for permanent data (NFT metadata, legal documents, history)
- More expensive than IPFS but guaranteed permanence

**Filecoin**:
- IPFS + economic incentives
- Storage miners paid to store data
- Cryptographic proofs verify storage

### Code Example — IPFS with Pinata

```javascript
// ipfs.js — Upload files and metadata to IPFS via Pinata
const FormData = require('form-data');
const axios = require('axios');
const fs = require('fs');
const path = require('path');

const PINATA_API_KEY = process.env.PINATA_API_KEY;
const PINATA_SECRET = process.env.PINATA_SECRET;

const pinataClient = axios.create({
  baseURL: 'https://api.pinata.cloud',
  headers: {
    pinata_api_key: PINATA_API_KEY,
    pinata_secret_api_key: PINATA_SECRET,
  },
});

// ─── Upload single file ────────────────────────────────────────
async function uploadFile(filePath, name) {
  const form = new FormData();
  form.append('file', fs.createReadStream(filePath));
  form.append('pinataMetadata', JSON.stringify({ name }));
  form.append('pinataOptions', JSON.stringify({ cidVersion: 1 }));

  const response = await pinataClient.post('/pinning/pinFileToIPFS', form, {
    maxBodyLength: Infinity,
    headers: form.getHeaders(),
  });

  return {
    cid: response.data.IpfsHash,
    uri: `ipfs://${response.data.IpfsHash}`,
    gatewayUrl: `https://gateway.pinata.cloud/ipfs/${response.data.IpfsHash}`,
  };
}

// ─── Upload entire folder (for NFT collection images) ─────────
async function uploadFolder(folderPath, folderName) {
  const form = new FormData();

  const files = fs.readdirSync(folderPath);
  for (const file of files) {
    const filePath = path.join(folderPath, file);
    form.append('file', fs.createReadStream(filePath), {
      filepath: `${folderName}/${file}`,
    });
  }

  form.append('pinataMetadata', JSON.stringify({ name: folderName }));
  form.append('pinataOptions', JSON.stringify({ wrapWithDirectory: true, cidVersion: 1 }));

  const response = await pinataClient.post('/pinning/pinFileToIPFS', form, {
    maxBodyLength: Infinity,
    headers: form.getHeaders(),
  });

  return {
    cid: response.data.IpfsHash,
    baseUri: `ipfs://${response.data.IpfsHash}/`,
  };
}

// ─── Upload JSON metadata ──────────────────────────────────────
async function uploadMetadata(metadata, name) {
  const response = await pinataClient.post('/pinning/pinJSONToIPFS', {
    pinataContent: metadata,
    pinataMetadata: { name },
    pinataOptions: { cidVersion: 1 },
  });

  return {
    cid: response.data.IpfsHash,
    uri: `ipfs://${response.data.IpfsHash}`,
  };
}

// ─── Generate NFT collection metadata ─────────────────────────
async function generateCollectionMetadata(imagesCID, traits) {
  const metadataList = [];

  for (let i = 1; i <= traits.length; i++) {
    const metadata = {
      name: `CoolNFT #${i}`,
      description: 'A unique CoolNFT from the collection',
      image: `ipfs://${imagesCID}/${i}.png`,
      attributes: traits[i - 1],
    };

    const { cid } = await uploadMetadata(metadata, `token-${i}`);
    metadataList.push({ tokenId: i, cid, uri: `ipfs://${cid}` });
    console.log(`Uploaded metadata for token ${i}: ipfs://${cid}`);
  }

  // Upload metadata folder for entire collection
  const { baseUri } = await uploadFolder('./metadata', 'cool-nft-metadata');
  console.log('Collection base URI:', baseUri);

  return baseUri;
}
```

---

## 15. Oracles & Chainlink

### Theory

**The Oracle Problem**: Blockchains are deterministic and isolated — smart contracts cannot access off-chain data (prices, weather, sports scores) natively. If every node got different data, consensus would break.

**Chainlink** solves this by creating a decentralized oracle network:
- Multiple independent nodes fetch real-world data
- Aggregate results (median) to eliminate single points of failure
- Report the aggregated result on-chain
- Cryptographic guarantees of data integrity

**Chainlink Services:**
- **Price Feeds**: ETH/USD, BTC/USD, etc. — used by every major DeFi protocol
- **VRF (Verifiable Random Function)**: Provably fair randomness on-chain
- **Automation (Keepers)**: Trigger smart contract functions based on conditions
- **CCIP**: Cross-chain interoperability protocol
- **Any API**: Fetch any external API data

### Code Example — Chainlink Integration

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";
import "@chainlink/contracts/src/v0.8/vrf/VRFConsumerBaseV2.sol";
import "@chainlink/contracts/src/v0.8/vrf/interfaces/VRFCoordinatorV2Interface.sol";

// ─── Price Feed ────────────────────────────────────────────────
contract PriceConsumer {
    AggregatorV3Interface internal priceFeed;

    // ETH/USD Mainnet: 0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419
    constructor(address feedAddress) {
        priceFeed = AggregatorV3Interface(feedAddress);
    }

    function getLatestPrice() public view returns (int256) {
        (
            uint80 roundId,
            int256 price,
            uint256 startedAt,
            uint256 updatedAt,
            uint80 answeredInRound
        ) = priceFeed.latestRoundData();

        // Validate data freshness
        require(updatedAt > 0, "Round not complete");
        require(block.timestamp - updatedAt < 3600, "Price data stale");
        require(answeredInRound >= roundId, "Stale round");
        require(price > 0, "Negative price");

        return price;  // 8 decimals for USD pairs
    }

    // Convert ETH amount to USD value
    function ethToUSD(uint256 ethAmount) public view returns (uint256) {
        int256 ethPrice = getLatestPrice();
        // ethPrice has 8 decimals, ethAmount has 18 decimals
        return (ethAmount * uint256(ethPrice)) / 1e18;
    }
}

// ─── VRF — Verifiable Random Function ─────────────────────────
contract NFTLottery is VRFConsumerBaseV2 {
    VRFCoordinatorV2Interface private coordinator;

    bytes32 private keyHash;         // Gas lane
    uint64 private subscriptionId;
    uint32 private callbackGasLimit = 100000;
    uint16 private requestConfirmations = 3;
    uint32 private numWords = 1;

    mapping(uint256 => address) public requestToSender;
    mapping(uint256 => uint256) public requestToResult;

    event WinnerPicked(address indexed winner, uint256 randomValue);

    constructor(
        address vrfCoordinator,
        bytes32 _keyHash,
        uint64 _subscriptionId
    ) VRFConsumerBaseV2(vrfCoordinator) {
        coordinator = VRFCoordinatorV2Interface(vrfCoordinator);
        keyHash = _keyHash;
        subscriptionId = _subscriptionId;
    }

    function requestRandomWinner() external returns (uint256 requestId) {
        requestId = coordinator.requestRandomWords(
            keyHash,
            subscriptionId,
            requestConfirmations,
            callbackGasLimit,
            numWords
        );
        requestToSender[requestId] = msg.sender;
    }

    // Called by Chainlink VRF node with random number
    function fulfillRandomWords(uint256 requestId, uint256[] memory randomWords)
        internal
        override
    {
        uint256 random = randomWords[0];
        requestToResult[requestId] = random;

        address requester = requestToSender[requestId];
        emit WinnerPicked(requester, random % 100);  // 0-99
    }
}
```

---

## 16. The Graph — Blockchain Indexing

### Theory

Reading events from the blockchain requires scanning every block — extremely slow and impractical for dApps. **The Graph** is a decentralized indexing protocol that:
- Indexes blockchain data into a queryable GraphQL API
- You define a **Subgraph** (what to index and how)
- Query historical data, aggregated stats, and relationships instantly

Without The Graph: `O(n blocks)` to read history.  
With The Graph: `O(1)` indexed query.

### Code Example — Subgraph Definition

```yaml
# subgraph.yaml — Define what to index
specVersion: 0.0.5
schema:
  file: ./schema.graphql

dataSources:
  - kind: ethereum
    name: DecentralizedMarketplace
    network: mainnet
    source:
      address: "0xYourContractAddress"
      abi: DecentralizedMarketplace
      startBlock: 18000000  # Block when contract was deployed
    mapping:
      kind: ethereum/events
      apiVersion: 0.0.7
      language: wasm/assemblyscript
      entities:
        - Item
        - User
        - Sale
      abis:
        - name: DecentralizedMarketplace
          file: ./abis/DecentralizedMarketplace.json
      eventHandlers:
        - event: ItemListed(indexed uint256,indexed address,uint256,string)
          handler: handleItemListed
        - event: ItemSold(indexed uint256,indexed address,indexed address,uint256)
          handler: handleItemSold
      file: ./src/mapping.ts
```

```graphql
# schema.graphql — Define your data model
type Item @entity {
  id: ID!
  tokenId: BigInt!
  seller: User!
  buyer: User
  title: String!
  price: BigDecimal!
  status: ItemStatus!
  createdAt: BigInt!
  soldAt: BigInt
  transaction: Bytes
}

type User @entity {
  id: ID!  # Ethereum address
  itemsListed: [Item!]! @derivedFrom(field: "seller")
  itemsPurchased: [Item!]! @derivedFrom(field: "buyer")
  totalSales: BigDecimal!
  totalPurchases: BigDecimal!
  itemCount: Int!
}

type Sale @entity {
  id: ID!
  item: Item!
  seller: User!
  buyer: User!
  price: BigDecimal!
  timestamp: BigInt!
  blockNumber: BigInt!
}

enum ItemStatus {
  LISTED
  SOLD
  CANCELLED
}
```

```typescript
// src/mapping.ts — Event handlers
import { BigDecimal, BigInt } from "@graphprotocol/graph-ts";
import { ItemListed, ItemSold } from "../generated/DecentralizedMarketplace/DecentralizedMarketplace";
import { Item, User, Sale } from "../generated/schema";

function getOrCreateUser(address: string): User {
  let user = User.load(address);
  if (!user) {
    user = new User(address);
    user.totalSales = BigDecimal.fromString("0");
    user.totalPurchases = BigDecimal.fromString("0");
    user.itemCount = 0;
    user.save();
  }
  return user;
}

export function handleItemListed(event: ItemListed): void {
  const item = new Item(event.params.itemId.toString());
  const seller = getOrCreateUser(event.params.seller.toHexString());

  item.tokenId = event.params.itemId;
  item.seller = seller.id;
  item.title = event.params.title;
  item.price = event.params.price.toBigDecimal().div(BigDecimal.fromString("1e18"));
  item.status = "LISTED";
  item.createdAt = event.block.timestamp;
  item.save();

  seller.itemCount += 1;
  seller.save();
}

export function handleItemSold(event: ItemSold): void {
  const item = Item.load(event.params.itemId.toString())!;
  const buyer = getOrCreateUser(event.params.buyer.toHexString());
  const seller = getOrCreateUser(event.params.seller.toHexString());

  const priceEth = event.params.price.toBigDecimal().div(BigDecimal.fromString("1e18"));

  item.status = "SOLD";
  item.buyer = buyer.id;
  item.soldAt = event.block.timestamp;
  item.save();

  seller.totalSales = seller.totalSales.plus(priceEth);
  buyer.totalPurchases = buyer.totalPurchases.plus(priceEth);
  seller.save();
  buyer.save();

  const sale = new Sale(event.transaction.hash.toHexString());
  sale.item = item.id;
  sale.seller = seller.id;
  sale.buyer = buyer.id;
  sale.price = priceEth;
  sale.timestamp = event.block.timestamp;
  sale.blockNumber = event.block.number;
  sale.save();
}
```

```javascript
// Query The Graph from your dApp
const SUBGRAPH_URL = 'https://api.thegraph.com/subgraphs/name/myorg/marketplace';

async function getRecentSales(limit = 10) {
  const query = `
    query RecentSales($limit: Int!) {
      sales(first: $limit, orderBy: timestamp, orderDirection: desc) {
        id
        price
        timestamp
        item { title }
        seller { id totalSales }
        buyer { id }
      }
    }
  `;

  const response = await fetch(SUBGRAPH_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ query, variables: { limit } }),
  });

  const { data } = await response.json();
  return data.sales;
}
```

---

## 17. Layer 2 Scaling Solutions

### Theory

Ethereum mainnet processes ~15 TPS at high cost. Layer 2s inherit Ethereum's security while processing thousands of TPS at fractions of the cost.

**Types of L2s:**

**Optimistic Rollups** (Optimism, Arbitrum):
- Execute transactions off-chain
- Post compressed transaction data to L1
- "Optimistic" — assume transactions are valid
- 7-day challenge period for fraud proofs
- EVM-compatible (easy to deploy existing contracts)
- 10-100x cheaper than L1

**ZK-Rollups** (zkSync, Polygon zkEVM, Starknet):
- Generate zero-knowledge proofs of transaction validity
- Instant finality (no challenge period)
- More complex to build; ZK-EVM is cutting edge
- Theoretically highest security

**Validium** (Immutable X):
- Like ZK-Rollup but data stored off-chain
- Cheaper but weaker data availability guarantees

**State Channels** (Lightning Network style):
- Bilateral off-chain channels
- Instant, zero fee within channel
- Complex to manage; specific use cases only

### Code Example — Deploying on Arbitrum / Optimism

```javascript
// Most existing Ethereum code works unchanged on Optimism/Arbitrum
// Just change the RPC URL and chain ID

// hardhat.config.js additions (already shown in Section 6)
// Deploy exactly the same as mainnet — full EVM compatibility

// Key differences to be aware of:
const L2_DIFFERENCES = {
  gasPrice: "Usually much lower — 0.1 to 1 gwei vs 20-100 gwei on L1",
  blockTime: "Arbitrum: ~250ms, Optimism: 2s (vs ~12s on L1)",
  finality: "Optimistic: 7-day withdrawal delay to L1. ZK: minutes.",
  opcodes: "Most L2s have slight differences in PUSH0, block.difficulty etc.",
};

// Bridging ETH from L1 to L2
const OPTIMISM_BRIDGE_ABI = [
  "function depositETH(uint32 _l2Gas, bytes calldata _data) external payable",
  "function withdrawETH(uint256 _amount, uint32 _l1Gas, bytes calldata _data) external",
];

async function bridgeToOptimism(amount, signer) {
  const L1_BRIDGE = '0x99C9fc46f92E8a1c0deC1b1747d010903E884bE1';
  const bridge = new ethers.Contract(L1_BRIDGE, OPTIMISM_BRIDGE_ABI, signer);

  const tx = await bridge.depositETH(
    200000,    // L2 gas limit for the deposit transaction
    '0x',      // No additional data
    { value: ethers.parseEther(amount.toString()) }
  );

  await tx.wait();
  console.log('Bridged to Optimism. Available in ~1-3 minutes.');
}

// Using Arbitrum SDK for more complex operations
const { Erc20Bridger, getL2Network } = require('@arbitrum/sdk');

async function bridgeERC20ToArbitrum(tokenAddress, amount, signer) {
  const l2Network = await getL2Network(42161); // Arbitrum One
  const erc20Bridger = new Erc20Bridger(l2Network);

  // Step 1: Approve bridge to spend tokens
  const approveTx = await erc20Bridger.approveToken({
    l1Signer: signer,
    erc20L1Address: tokenAddress,
  });
  await approveTx.wait();

  // Step 2: Deposit tokens
  const depositTx = await erc20Bridger.deposit({
    amount: ethers.parseEther(amount),
    erc20L1Address: tokenAddress,
    l1Signer: signer,
    l2Provider: new ethers.JsonRpcProvider(process.env.ARBITRUM_RPC),
  });

  const receipt = await depositTx.wait();
  console.log('Deposit tx:', receipt.transactionHash);
  console.log('Tokens available on Arbitrum in ~10-15 minutes');
}
```

---

## 18. Cross-Chain Bridges

### Theory

Different blockchains are isolated — Bitcoin can't directly send value to Ethereum. Bridges enable cross-chain asset transfer.

**Bridge Mechanisms:**
- **Lock & Mint**: Lock token on chain A, mint wrapped token on chain B
- **Burn & Release**: Burn wrapped token on chain B, release original on chain A
- **Liquidity Pools**: Atomic swaps via liquidity pools on both chains (Connext, Hop)
- **Message Passing**: Generic cross-chain messages (LayerZero, Wormhole, CCIP)

**Bridge Risks (bridges have been hacked for $2B+)**:
- Ronin Bridge: $625M (Axie Infinity)
- Wormhole: $320M
- Nomad: $190M
- Never bridge more than you can afford to lose to bridge exploits

**Safer Alternatives:**
- Use official L2 bridges (slow but safe)
- Use native interoperability (CCIP, LayerZero for messaging)

### Code Example — LayerZero Cross-Chain Messaging

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@layerzerolabs/solidity-examples/contracts/lzApp/NonblockingLzApp.sol";

/**
 * @title CrossChainCounter
 * @notice Increment a counter on another chain using LayerZero
 */
contract CrossChainCounter is NonblockingLzApp {
    uint256 public counter;

    event MessageReceived(uint16 srcChainId, uint256 newCounter);
    event MessageSent(uint16 dstChainId, uint256 counter);

    constructor(address _lzEndpoint) NonblockingLzApp(_lzEndpoint) {}

    // Send increment to another chain
    function incrementOnChain(uint16 dstChainId) external payable {
        bytes memory payload = abi.encode(counter + 1);

        // Estimate fee
        (uint256 fee, ) = lzEndpoint.estimateFees(dstChainId, address(this), payload, false, bytes(""));
        require(msg.value >= fee, "Insufficient fee for cross-chain message");

        _lzSend(
            dstChainId,
            payload,
            payable(msg.sender),   // Refund extra ETH to sender
            address(0x0),          // ZRO payment address (not used)
            bytes(""),             // Adapter params
            msg.value
        );

        emit MessageSent(dstChainId, counter + 1);
    }

    // Receive message from another chain
    function _nonblockingLzReceive(
        uint16 srcChainId,
        bytes memory,
        uint64,
        bytes memory _payload
    ) internal override {
        uint256 newCounter = abi.decode(_payload, (uint256));
        counter = newCounter;
        emit MessageReceived(srcChainId, newCounter);
    }
}
```

---

## 19. DAOs — Decentralized Autonomous Organizations

### Theory

A **DAO** is an organization governed by smart contracts and token holders, with no central leadership. Rules are encoded in code; governance is executed on-chain.

**DAO Governance Flow:**
1. Token holder creates a **Proposal** (e.g., "Send 100K USDC to fund development")
2. Token holders **vote** during the voting period (weighted by token balance)
3. If quorum is reached and vote passes, a **timelock** delay begins (security period)
4. After timelock, the proposal is **executed** automatically by the smart contract

**DAO Frameworks:**
- **OpenZeppelin Governor**: Audited, modular, industry standard
- **Compound Governor Bravo**: Used by Compound, Uniswap
- **Aragon**: Full DAO platform with UI
- **Snapshot**: Off-chain voting (gasless, no binding on-chain execution)

### Code Example — OpenZeppelin Governor DAO

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/governance/Governor.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorSettings.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorCountingSimple.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorVotes.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorVotesQuorumFraction.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorTimelockControl.sol";

/**
 * @title MyDAO Governor
 * @notice On-chain governance for MyDAO
 */
contract MyDAOGovernor is
    Governor,
    GovernorSettings,
    GovernorCountingSimple,
    GovernorVotes,
    GovernorVotesQuorumFraction,
    GovernorTimelockControl
{
    constructor(IVotes _token, TimelockController _timelock)
        Governor("MyDAO Governor")
        GovernorSettings(
            7200,         // 1 day voting delay (in blocks, ~12s/block)
            50400,        // 1 week voting period
            100000e18     // 100K tokens required to create proposal
        )
        GovernorVotes(_token)
        GovernorVotesQuorumFraction(4)   // 4% quorum required
        GovernorTimelockControl(_timelock)
    {}

    // Required overrides
    function votingDelay() public view override(Governor, GovernorSettings) returns (uint256) {
        return super.votingDelay();
    }

    function votingPeriod() public view override(Governor, GovernorSettings) returns (uint256) {
        return super.votingPeriod();
    }

    function quorum(uint256 blockNumber)
        public view override(Governor, GovernorVotesQuorumFraction) returns (uint256)
    {
        return super.quorum(blockNumber);
    }

    function state(uint256 proposalId)
        public view override(Governor, GovernorTimelockControl) returns (ProposalState)
    {
        return super.state(proposalId);
    }

    function proposalNeedsQueuing(uint256 proposalId)
        public view override(Governor, GovernorTimelockControl) returns (bool)
    {
        return super.proposalNeedsQueuing(proposalId);
    }

    function proposalThreshold()
        public view override(Governor, GovernorSettings) returns (uint256)
    {
        return super.proposalThreshold();
    }

    function _queueOperations(uint256 proposalId, address[] memory targets,
        uint256[] memory values, bytes[] memory calldatas, bytes32 descriptionHash)
        internal override(Governor, GovernorTimelockControl) returns (uint48)
    {
        return super._queueOperations(proposalId, targets, values, calldatas, descriptionHash);
    }

    function _executeOperations(uint256 proposalId, address[] memory targets,
        uint256[] memory values, bytes[] memory calldatas, bytes32 descriptionHash)
        internal override(Governor, GovernorTimelockControl)
    {
        super._executeOperations(proposalId, targets, values, calldatas, descriptionHash);
    }

    function _cancel(address[] memory targets, uint256[] memory values,
        bytes[] memory calldatas, bytes32 descriptionHash)
        internal override(Governor, GovernorTimelockControl) returns (uint256)
    {
        return super._cancel(targets, values, calldatas, descriptionHash);
    }

    function _executor()
        internal view override(Governor, GovernorTimelockControl) returns (address)
    {
        return super._executor();
    }
}
```

```javascript
// dao-interact.js — Creating and voting on proposals
async function createProposal(governor, treasuryAddress, recipientAddress, amount) {
  const transferCalldata = treasury.interface.encodeFunctionData('transfer', [
    recipientAddress,
    ethers.parseEther(amount.toString()),
  ]);

  const description = `
# Fund Developer Grant

## Summary
Send ${amount} ETH to ${recipientAddress} for Q1 2024 development work.

## Motivation
The team has completed all milestones for the previous quarter.

## Specification
Transfer ${amount} ETH from treasury to ${recipientAddress}.
  `;

  const proposalTx = await governor.propose(
    [treasuryAddress],         // targets
    [0],                       // values (ETH to send with calls)
    [transferCalldata],        // calldatas
    description
  );

  const receipt = await proposalTx.wait();
  const proposalId = receipt.logs[0].args.proposalId;

  console.log('Proposal created:', proposalId.toString());
  return proposalId;
}

async function castVote(governor, proposalId, support, reason) {
  // support: 0 = Against, 1 = For, 2 = Abstain
  const tx = await governor.castVoteWithReason(proposalId, support, reason);
  await tx.wait();
  console.log('Vote cast:', support === 1 ? 'FOR' : support === 0 ? 'AGAINST' : 'ABSTAIN');
}
```

---

## 20. Frontend dApp Development

### Theory

dApp frontends use the same technologies as regular web apps (React, Next.js) but add:
- **Wallet connection**: RainbowKit, ConnectKit, Web3Modal
- **Smart contract hooks**: wagmi, viem
- **Transaction management**: State machines for pending/confirmed/failed txs
- **Chain switching**: Handle multiple networks
- **ENS display**: Show `.eth` names instead of raw addresses

**wagmi + viem** is the modern industry standard stack:
- `viem`: Low-level, type-safe Ethereum utilities
- `wagmi`: React hooks for Ethereum (wraps viem)
- `RainbowKit`: Beautiful wallet connection UI

### Code Example — React dApp with wagmi

```javascript
// app/providers.jsx — Setup wagmi and RainbowKit
import { WagmiProvider, createConfig, http } from 'wagmi';
import { mainnet, polygon, arbitrum, optimism } from 'wagmi/chains';
import { RainbowKitProvider, getDefaultConfig } from '@rainbow-me/rainbowkit';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import '@rainbow-me/rainbowkit/styles.css';

const config = getDefaultConfig({
  appName: 'My dApp',
  projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_ID,
  chains: [mainnet, polygon, arbitrum, optimism],
  transports: {
    [mainnet.id]:  http(process.env.NEXT_PUBLIC_MAINNET_RPC),
    [polygon.id]:  http(process.env.NEXT_PUBLIC_POLYGON_RPC),
    [arbitrum.id]: http(process.env.NEXT_PUBLIC_ARBITRUM_RPC),
    [optimism.id]: http(process.env.NEXT_PUBLIC_OPTIMISM_RPC),
  },
});

const queryClient = new QueryClient();

export function Providers({ children }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        <RainbowKitProvider>
          {children}
        </RainbowKitProvider>
      </QueryClientProvider>
    </WagmiProvider>
  );
}
```

```javascript
// components/NFTMint.jsx — Complete minting component
import { useState } from 'react';
import {
  useAccount, useReadContract, useWriteContract,
  useWaitForTransactionReceipt, useBalance
} from 'wagmi';
import { ConnectButton } from '@rainbow-me/rainbowkit';
import { parseEther, formatEther } from 'viem';

const NFT_ADDRESS = '0xYourNFTContractAddress';
const NFT_ABI = [
  { name: 'mint', type: 'function', stateMutability: 'payable',
    inputs: [{ name: 'quantity', type: 'uint256' }], outputs: [] },
  { name: 'mintPrice', type: 'function', stateMutability: 'view',
    inputs: [], outputs: [{ type: 'uint256' }] },
  { name: 'totalSupply', type: 'function', stateMutability: 'view',
    inputs: [], outputs: [{ type: 'uint256' }] },
  { name: 'MAX_SUPPLY', type: 'function', stateMutability: 'view',
    inputs: [], outputs: [{ type: 'uint256' }] },
  { name: 'publicSaleActive', type: 'function', stateMutability: 'view',
    inputs: [], outputs: [{ type: 'bool' }] },
];

export function NFTMint() {
  const [quantity, setQuantity] = useState(1);
  const { address, isConnected } = useAccount();

  // Read contract state
  const { data: mintPrice } = useReadContract({
    address: NFT_ADDRESS, abi: NFT_ABI, functionName: 'mintPrice',
  });
  const { data: totalSupply } = useReadContract({
    address: NFT_ADDRESS, abi: NFT_ABI, functionName: 'totalSupply',
    watch: true,  // Auto-refresh every block
  });
  const { data: maxSupply } = useReadContract({
    address: NFT_ADDRESS, abi: NFT_ABI, functionName: 'MAX_SUPPLY',
  });
  const { data: saleActive } = useReadContract({
    address: NFT_ADDRESS, abi: NFT_ABI, functionName: 'publicSaleActive',
  });
  const { data: balance } = useBalance({ address });

  // Write contract (mint)
  const { writeContract, data: txHash, isPending, error } = useWriteContract();

  // Wait for transaction confirmation
  const { isLoading: isConfirming, isSuccess } = useWaitForTransactionReceipt({
    hash: txHash,
  });

  const totalCost = mintPrice ? mintPrice * BigInt(quantity) : 0n;
  const hasEnoughETH = balance?.value ? balance.value >= totalCost : false;

  function handleMint() {
    if (!mintPrice) return;
    writeContract({
      address: NFT_ADDRESS,
      abi: NFT_ABI,
      functionName: 'mint',
      args: [BigInt(quantity)],
      value: totalCost,
    });
  }

  return (
    <div className="mint-container">
      <h2>Mint CoolNFT</h2>

      {totalSupply !== undefined && maxSupply !== undefined && (
        <p>{totalSupply.toString()} / {maxSupply.toString()} minted</p>
      )}

      {!isConnected ? (
        <ConnectButton />
      ) : (
        <>
          <div>
            <label>Quantity:</label>
            <input
              type="number"
              min="1" max="5"
              value={quantity}
              onChange={e => setQuantity(parseInt(e.target.value))}
            />
          </div>

          {mintPrice && (
            <p>Total: {formatEther(totalCost)} ETH</p>
          )}

          {!hasEnoughETH && <p style={{color: 'red'}}>Insufficient ETH balance</p>}

          <button
            onClick={handleMint}
            disabled={!saleActive || isPending || isConfirming || !hasEnoughETH}
          >
            {isPending ? 'Confirm in wallet...' :
             isConfirming ? 'Confirming...' :
             isSuccess ? '✅ Minted!' :
             !saleActive ? 'Sale not active' :
             `Mint ${quantity} NFT${quantity > 1 ? 's' : ''}`}
          </button>

          {txHash && (
            <a href={`https://etherscan.io/tx/${txHash}`} target="_blank">
              View on Etherscan
            </a>
          )}

          {error && <p style={{color: 'red'}}>{error.shortMessage}</p>}
        </>
      )}
    </div>
  );
}
```

---

## 21. Gas Optimization

### Theory

Gas is the fee paid for computation on Ethereum. Gas optimization = making contracts cheaper to use. With a contract handling millions of transactions, small optimizations save significant ETH.

**Gas Costs (approximate EVM opcodes):**
- SSTORE (write storage): 20,000 gas (first write), 2,900 (update)
- SLOAD (read storage): 2,100 gas
- MLOAD/MSTORE (memory): 3 gas
- ADD, MUL (arithmetic): 3-5 gas
- External call: 700+ gas
- Deploy contract: varies (200 gas/byte of bytecode)

**Optimization Techniques:**

| Technique | Gas Saved | Notes |
|-----------|-----------|-------|
| `uint256` over smaller types | Saves packing | Smaller types save on storage, not computation |
| Pack struct variables | 20,000/slot | Multiple variables in one 32-byte slot |
| `calldata` instead of `memory` | ~300/call | For external function parameters |
| `unchecked` arithmetic | ~150/op | When overflow is impossible |
| Cache storage reads | 2,000/read | Store in local variable if reading twice |
| Events over storage | 375/topic | For data only needed off-chain |
| Short-circuit `&&` / `||` | Varies | Put cheapest condition first |
| `immutable` variables | ~200 | Set once in constructor, stored in bytecode |

### Code Example — Gas Optimization Patterns

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract GasOptimized {
    // ─── 1. Struct Packing ─────────────────────────────────────
    // ❌ Wastes storage — each variable gets its own 32-byte slot
    struct IneffcientUser {
        uint256 id;       // slot 0
        bool active;      // slot 1 (wastes 31 bytes!)
        uint256 balance;  // slot 2
        address wallet;   // slot 3
    }

    // ✅ Packed — active + wallet + id fit in fewer slots
    struct EfficientUser {
        uint128 id;       // \
        bool active;      //  } Together in slot 0 (uses 21 bytes)
        address wallet;   // /
        uint256 balance;  // slot 1
    }

    // ─── 2. Cache Storage Reads ────────────────────────────────
    uint256 public storedValue;
    uint256[] public items;

    // ❌ Reads `items.length` from storage every iteration (expensive)
    function inefficientLoop() external view returns (uint256 sum) {
        for (uint256 i = 0; i < items.length; i++) {  // items.length = SLOAD each time
            sum += items[i];
        }
    }

    // ✅ Cache length in local variable (memory is cheap)
    function efficientLoop() external view returns (uint256 sum) {
        uint256 length = items.length;  // One SLOAD
        for (uint256 i; i < length;) {
            sum += items[i];
            unchecked { ++i; }  // Saves ~150 gas vs i++ (no overflow check)
        }
    }

    // ─── 3. Unchecked Arithmetic ───────────────────────────────
    // ✅ Use unchecked when overflow is impossible
    function countUp(uint256 n) external pure returns (uint256 result) {
        for (uint256 i; i < n;) {
            unchecked { result += i; ++i; }  // i < n guarantees no overflow
        }
    }

    // ─── 4. Calldata over Memory for External Functions ────────
    // ❌ Copies array to memory
    function processArrayMemory(uint256[] memory data) external pure returns (uint256) {
        uint256 sum;
        for (uint256 i; i < data.length;) {
            sum += data[i];
            unchecked { ++i; }
        }
        return sum;
    }

    // ✅ Reads from calldata directly (no copy)
    function processArrayCalldata(uint256[] calldata data) external pure returns (uint256) {
        uint256 sum;
        uint256 length = data.length;
        for (uint256 i; i < length;) {
            sum += data[i];
            unchecked { ++i; }
        }
        return sum;
    }

    // ─── 5. Custom Errors (cheaper than string revert) ─────────
    // ❌ String error — stores string in bytecode, costs gas to REVERT
    function oldError(uint256 x) external pure {
        require(x > 0, "Value must be positive");
    }

    // ✅ Custom error — 4 bytes vs full string, same info via ABI
    error ValueMustBePositive(uint256 provided);

    function newError(uint256 x) external pure {
        if (x == 0) revert ValueMustBePositive(x);
    }

    // ─── 6. Immutable vs Constant ──────────────────────────────
    // Constants: known at compile time, inlined as literals
    uint256 public constant MAX_SUPPLY = 10_000;  // No SLOAD

    // Immutables: set in constructor, stored in bytecode (no SLOAD)
    address public immutable factory;
    constructor(address _factory) { factory = _factory; }

    // ─── 7. Use Mappings over Arrays for Lookups ───────────────
    // ❌ O(n) to find if address is in array
    address[] public whitelistArray;

    // ✅ O(1) lookup
    mapping(address => bool) public whitelistMap;
}
```

---

## 22. MEV — Maximal Extractable Value

### Theory

**MEV** is profit that can be extracted by reordering, inserting, or censoring transactions within a block. Validators/miners control transaction ordering and can profit by:

**Front-running**: See a pending profitable trade, submit same trade with higher gas to execute first.

**Sandwich Attack**: See a large DEX trade pending:
1. Buy before the trade (price goes up due to victim's trade)
2. Victim's trade executes at worse price
3. Sell immediately after (profit from price impact victim created)

**Arbitrage**: Exploit price differences between DEXes in the same block. Pure arbitrage is "good MEV" — restores price equilibrium.

**Liquidations**: Race to liquidate undercollateralized DeFi positions for the liquidation bonus.

**MEV Protection:**
- Use **Flashbots Protect** (private transaction pool)
- Use **MEV-aware DEX design** (commit-reveal, batch auctions)
- Set strict **slippage tolerance** on trades
- Use **private mempools** (Flashbots, Eden, Manifold)

### Code Example — MEV Protection

```javascript
// Send private transaction via Flashbots (bypasses public mempool)
const { FlashbotsBundleProvider } = require('@flashbots/ethers-provider-bundle');
const { ethers } = require('ethers');

async function sendPrivateTransaction(wallet, txRequest) {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);

  const flashbotsProvider = await FlashbotsBundleProvider.create(
    provider,
    wallet,
    'https://relay.flashbots.net',
    'mainnet'
  );

  const blockNumber = await provider.getBlockNumber();

  // Bundle: group transactions to execute atomically
  const bundle = [
    {
      transaction: txRequest,
      signer: wallet,
    },
  ];

  // Submit to Flashbots — not broadcast to public mempool
  const simulation = await flashbotsProvider.simulate(bundle, blockNumber + 1);

  if ('error' in simulation) {
    throw new Error(`Simulation failed: ${simulation.error.message}`);
  }

  console.log(`Simulated gas used: ${simulation.totalGasUsed}`);

  // Submit for next 5 blocks
  for (let targetBlock = blockNumber + 1; targetBlock <= blockNumber + 5; targetBlock++) {
    const response = await flashbotsProvider.sendBundle(bundle, targetBlock);
    const resolution = await response.wait();

    if (resolution === 0) {
      console.log(`✅ Bundle included in block ${targetBlock}`);
      return;
    } else if (resolution === 1) {
      console.log(`Block ${targetBlock} passed — retrying...`);
    }
  }

  throw new Error('Bundle not included in 5 blocks');
}
```

---

## 23. Zero-Knowledge Proofs

### Theory

**Zero-Knowledge Proofs (ZKPs)** allow one party (prover) to prove to another (verifier) that a statement is true, without revealing any information beyond the truth of the statement itself.

**Example**: Prove "I know the password" without revealing the password. Prove "My balance is > 1000" without revealing the balance.

**Types:**
- **zk-SNARKs** (Succinct Non-interactive Arguments of Knowledge): Small proofs, fast verification. Requires trusted setup.
- **zk-STARKs** (Scalable Transparent Arguments of Knowledge): No trusted setup. Larger proofs. Quantum-resistant.
- **Groth16, PLONK, FFLONK**: Specific proving schemes.

**Applications in Web3:**
- ZK-Rollups (validity proofs for L2 batches)
- Private transactions (Tornado Cash, Aztec)
- Identity (prove you're over 18 without revealing age)
- Voting (prove you voted correctly without revealing vote)
- On-chain games (hidden information)

### Code Example — ZK Proof with snarkjs (Circom)

```circom
// circuits/AgeVerification.circom — Prove age > 18 without revealing exact age
pragma circom 2.0.0;

include "../node_modules/circomlib/circuits/comparators.circom";

template AgeVerification() {
    // Private inputs (not revealed)
    signal input age;
    signal input birthYearSalt;  // Prevents brute-force

    // Public inputs (revealed to verifier)
    signal input minAge;         // = 18
    signal input commitment;     // = hash(age, salt) — proves input is correct

    // Output
    signal output isOldEnough;   // 1 if age >= minAge, else circuit fails

    // Verify the commitment matches (proves age is real, not made up)
    component hasher = Poseidon(2);
    hasher.inputs[0] <== age;
    hasher.inputs[1] <== birthYearSalt;
    hasher.out === commitment;

    // Prove age >= minAge
    component gte = GreaterEqThan(8);  // 8-bit comparison (max 255)
    gte.in[0] <== age;
    gte.in[1] <== minAge;

    isOldEnough <== gte.out;

    // Constraint: age must be >= minAge (fails otherwise)
    isOldEnough === 1;
}

component main { public [minAge, commitment] } = AgeVerification();
```

```javascript
// zk-proof.js — Generate and verify ZK proofs
const snarkjs = require('snarkjs');
const { buildPoseidon } = require('circomlibjs');

async function generateAgeProof(age, salt) {
  const poseidon = await buildPoseidon();

  // Create commitment (public hash of private inputs)
  const commitment = poseidon.F.toString(poseidon([age, salt]));

  const input = {
    age: age,
    birthYearSalt: salt,
    minAge: 18,
    commitment: commitment,
  };

  console.log('Generating ZK proof...');
  const { proof, publicSignals } = await snarkjs.groth16.fullProve(
    input,
    'circuits/AgeVerification_js/AgeVerification.wasm',
    'circuits/AgeVerification_final.zkey'
  );

  console.log('Proof generated:', proof);
  console.log('Public signals:', publicSignals);

  return { proof, publicSignals };
}

async function verifyAgeProof(proof, publicSignals) {
  const vKey = JSON.parse(require('fs').readFileSync('circuits/verification_key.json'));

  const isValid = await snarkjs.groth16.verify(vKey, publicSignals, proof);
  return isValid;
}

// On-chain verification (Solidity verifier generated by snarkjs)
// snarkjs zkey export solidityverifier AgeVerification_final.zkey AgeVerifier.sol
```

---

## 24. Web3 Backend & Infrastructure

### Theory

dApps need off-chain infrastructure for:
- Serving the frontend (static hosting or Next.js)
- API for complex queries (database, caching)
- Transaction relay (gasless transactions via meta-transactions)
- Event processing (webhooks, notifications)
- Off-chain order books, matching engines

**Node Infrastructure:**
- **Alchemy**: Most popular, rate limits, webhooks, enhanced APIs
- **Infura**: Original, owned by ConsenSys
- **QuickNode**: Fast, multiple chains
- **Self-hosted (Geth/Erigon)**: Full control, no rate limits, complex to run

**Transaction Monitoring:**
- **Alchemy Webhooks**: Real-time notification on tx/address activity
- **Moralis Streams**: Multi-chain event monitoring
- **Custom listener**: WebSocket subscription to your contracts

### Code Example — Backend Event Processing

```javascript
// event-processor.js — Process blockchain events and store in DB
const { ethers } = require('ethers');
const { Queue, Worker } = require('bullmq');

const MARKETPLACE_ABI = [
  "event ItemListed(uint256 indexed itemId, address indexed seller, uint256 price, string title)",
  "event ItemSold(uint256 indexed itemId, address indexed seller, address indexed buyer, uint256 price)",
];

class BlockchainEventProcessor {
  constructor(contractAddress, rpcUrl, db) {
    this.provider = new ethers.WebSocketProvider(rpcUrl);
    this.contract = new ethers.Contract(contractAddress, MARKETPLACE_ABI, this.provider);
    this.db = db;
    this.queue = new Queue('blockchain-events', { connection: { host: 'localhost', port: 6379 } });
  }

  start() {
    console.log('Starting blockchain event listener...');

    this.contract.on('ItemListed', async (itemId, seller, price, title, event) => {
      await this.queue.add('item-listed', {
        itemId: itemId.toString(),
        seller,
        price: price.toString(),
        title,
        blockNumber: event.log.blockNumber,
        txHash: event.log.transactionHash,
        timestamp: Date.now(),
      });
    });

    this.contract.on('ItemSold', async (itemId, seller, buyer, price, event) => {
      await this.queue.add('item-sold', {
        itemId: itemId.toString(),
        seller,
        buyer,
        price: price.toString(),
        blockNumber: event.log.blockNumber,
        txHash: event.log.transactionHash,
        timestamp: Date.now(),
      });
    });

    // Handle disconnection — reconnect automatically
    this.provider.on('error', async (error) => {
      console.error('Provider error, reconnecting...', error.message);
      await this.reconnect();
    });

    console.log('Event listener active');
  }

  // Process queued events (separate worker process)
  startWorker() {
    const worker = new Worker('blockchain-events', async (job) => {
      switch (job.name) {
        case 'item-listed':
          await this.processItemListed(job.data);
          break;
        case 'item-sold':
          await this.processItemSold(job.data);
          await this.sendNotification(job.data);
          break;
      }
    }, { connection: { host: 'localhost', port: 6379 } });

    worker.on('completed', job => console.log(`Processed: ${job.name} ${job.id}`));
    worker.on('failed', (job, err) => console.error(`Failed: ${job.name}`, err));
  }

  async processItemListed({ itemId, seller, price, title, txHash }) {
    await this.db.items.upsert({
      where: { itemId },
      update: {},
      create: {
        itemId,
        seller: seller.toLowerCase(),
        price: ethers.formatEther(price),
        title,
        status: 'LISTED',
        txHash,
      },
    });
  }

  async processItemSold({ itemId, buyer, price, txHash }) {
    await this.db.items.update({
      where: { itemId },
      data: {
        status: 'SOLD',
        buyer: buyer.toLowerCase(),
        soldAt: new Date(),
        soldTxHash: txHash,
      },
    });
  }

  async sendNotification({ seller, buyer, price, itemId }) {
    // Send push notification / email to seller
    await notificationService.send({
      to: seller,
      type: 'ITEM_SOLD',
      data: { itemId, buyer, price: ethers.formatEther(price) },
    });
  }

  async reconnect() {
    await new Promise(r => setTimeout(r, 5000));
    this.provider = new ethers.WebSocketProvider(process.env.WSS_URL);
    this.contract = new ethers.Contract(
      this.contract.target, MARKETPLACE_ABI, this.provider
    );
    this.start();
  }
}
```

---

## 25. Web3 DevOps & Production Checklist

### Deployment Checklist

#### Smart Contract Pre-Deployment
- [ ] 100% test coverage on all contracts
- [ ] External audit completed (Trail of Bits, OpenZeppelin, Certora)
- [ ] Fuzzing tests run (Echidna, Foundry fuzzer)
- [ ] Gas report reviewed and optimized
- [ ] Contract size < 24KB (Spurious Dragon limit)
- [ ] All state variables initialized correctly
- [ ] Constructor arguments verified
- [ ] Proxy admin / upgrade ownership secured (multisig)
- [ ] Emergency pause function implemented
- [ ] No `selfdestruct` unless explicitly needed
- [ ] Events emitted for all state changes
- [ ] No sensitive data on-chain (even in constructor args — all tx data is public)

#### Deployment Security
- [ ] Deploy with hardware wallet or multisig (not hot wallet)
- [ ] Deployer private key generated on air-gapped machine
- [ ] Deployment scripts tested on testnet first
- [ ] Constructor arguments double-checked before broadcast
- [ ] Contract verified on Etherscan immediately after deploy
- [ ] Ownership transferred to multisig (Gnosis Safe) after deploy
- [ ] Admin functions gated behind timelock
- [ ] Deployment artifacts committed to version control

#### Post-Deployment
- [ ] Verify contract source on Etherscan / Blockscout
- [ ] Update frontend with new contract address
- [ ] Update The Graph subgraph startBlock
- [ ] Test all frontend flows on mainnet with small amounts
- [ ] Set up monitoring (Tenderly, Forta, OpenZeppelin Defender)
- [ ] Set up alerts for unusual contract activity
- [ ] Document all contract addresses and deployment txs

#### Infrastructure
- [ ] Multiple RPC providers configured (Alchemy + Infura fallback)
- [ ] WebSocket subscriptions with auto-reconnect
- [ ] Event processing queue with dead-letter queue
- [ ] Block reorganization handling (re-process recent blocks)
- [ ] IPFS data pinned on multiple services (Pinata + NFT.Storage)
- [ ] Frontend deployed to decentralized hosting (IPFS/Arweave) + IPNS/ENS
- [ ] Rate limiting on all API endpoints
- [ ] Cache for frequent blockchain reads (Redis)

#### Security
- [ ] No private keys in environment variables in production (use HSM/KMS)
- [ ] All admin operations require multisig (Gnosis Safe, 3-of-5 minimum)
- [ ] Timelock on all governance actions (minimum 24 hours)
- [ ] Incident response plan documented
- [ ] Bug bounty program active (Immunefi)
- [ ] Circuit breaker / pause mechanism tested
- [ ] Flash loan attack scenarios analyzed
- [ ] Front-running analysis done for critical functions

#### Monitoring
- [ ] Tenderly alerts for unusual transactions
- [ ] Forta bots monitoring for known attack patterns
- [ ] Discord/Telegram webhook for contract events
- [ ] TVL (Total Value Locked) dashboard
- [ ] Gas price monitoring
- [ ] Governance proposal monitoring
- [ ] Price oracle deviation alerts

---

## References

- [Ethereum Documentation](https://ethereum.org/developers) — Official Ethereum dev docs
- [Solidity Docs](https://docs.soliditylang.org/) — Official Solidity language reference
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/) — Audited contract library
- [Hardhat Docs](https://hardhat.org/docs) — Development environment
- [Foundry Book](https://book.getfoundry.sh/) — Alternative dev environment (Rust-based, faster)
- [Ethers.js Docs](https://docs.ethers.org/v6/) — JavaScript Ethereum library
- [wagmi Docs](https://wagmi.sh/) — React hooks for Ethereum
- [The Graph Docs](https://thegraph.com/docs/) — Blockchain indexing
- [Chainlink Docs](https://docs.chain.link/) — Oracle network
- [IPFS Docs](https://docs.ipfs.tech/) — Decentralized storage
- [Trail of Bits Blog](https://blog.trailofbits.com/) — Smart contract security research
- [Consensys Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/) — Security patterns
- [DeFiHack Analysis](https://rekt.news/) — Post-mortems of DeFi exploits
- [EIPs](https://eips.ethereum.org/) — Ethereum Improvement Proposals
- [Alchemy University](https://www.alchemy.com/university) — Free Web3 courses

---

*Generated for industry-standard Web3 development. The blockchain space evolves rapidly — always check for latest EIPs, audit reports, and security advisories before production deployment.*