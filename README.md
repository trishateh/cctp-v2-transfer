# CCTP V2 USDC Transfer

A Node.js script that demonstrates how to transfer USDC tokens from **Ethereum Sepolia testnet** to **Sei testnet** using Circle's Cross-Chain Transfer Protocol (CCTP) V2.

## Overview

The script performs a complete cross-chain USDC transfer using the following five-step process:

1. **Approve**: Approve the TokenMessenger contract to spend USDC
2. **Burn**: Burn USDC on the source chain (Ethereum Sepolia)
3. **Retrieve**: Get attestation from Circle's API
4. **Mint**: Mint USDC on the destination chain (Sei testnet)

## Prerequisites

Before running the script, ensure you have:

### 1. Development Environment

- **Node.js** (v16 or higher) and **npm** installed
- A code editor (VS Code recommended)

### 2. Wallet Setup

- A **MetaMask** wallet or similar non-custodial wallet
- **Private key** for your wallet (keep this secure!)

### 3. Testnet Tokens

- **Sepolia ETH** for gas fees on Ethereum Sepolia
  - Get from [Sepolia ETH Faucet](https://sepoliafaucet.com/)
- **Sepolia USDC** for the transfer
  - Get from [Circle Faucet](https://faucet.circle.com/)
- **SEI tokens** for gas fees on Sei testnet
  - Get from [Sei Faucet](https://faucet.sei-mainnet.io/)

## Installation

1. **Clone or download this repository**

   ```bash
   git clone <your-repo-url>
   cd cctp-v2-transfer
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root:

   ```bash
   echo "PRIVATE_KEY=your-private-key-here" > .env
   echo "RECIPIENT_ADDRESS=your-destination-wallet-address" >> .env
   ```

   Replace:

   - `your-private-key-here` with your wallet's private key (without 0x prefix)
   - `your-destination-wallet-address` with the address that should receive USDC on Sei testnet

   ⚠️ **Security Warning**: Never share your private key or commit the `.env` file to version control.

## Configuration

The script includes several configurable parameters in `transfer.js`:

```javascript
// Transfer amount (1 USDC = 1,000,000 subunits)
const AMOUNT = 1_000_000n; // 1 USDC

// Maximum fee for fast transfer (0.0005 USDC)
const maxFee = 500n;

// Contract addresses (pre-configured for testnets)
const ETHEREUM_SEPOLIA_USDC = "0x1c7d4b196cb0c7b01d743fbc6116a902379c7238";
const ETHEREUM_SEPOLIA_TOKEN_MESSENGER =
  "0x8fe6b999dc680ccfdd5bf7eb0974218be2542daa";
const SEI_MESSAGE_TRANSMITTER = "0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275";
```

## Usage

Run the transfer script:

```bash
npm start
```

Or directly with Node.js:

```bash
node transfer.js
```

### Expected Output

The script will log progress through each step:

```
Approving USDC transfer...
USDC Approval Tx: 0x[transaction-hash]
Burning USDC on Ethereum Sepolia...
Burn Tx: 0x[transaction-hash]
Retrieving attestation...
Waiting for attestation...
Attestation retrieved successfully!
Minting USDC on Sei Testnet...
Mint Tx: 0x[transaction-hash]
USDC transfer completed!
```

## How It Works

### Step 1: Approve USDC Transfer

The script first approves the Ethereum Sepolia TokenMessenger contract to spend USDC tokens from your wallet.

### Step 2: Burn USDC

Calls `depositForBurn` on the TokenMessenger contract to burn USDC on Ethereum Sepolia and initiate the cross-chain transfer.

### Step 3: Wait for Attestation

Polls Circle's attestation service to get the cryptographic proof needed to mint tokens on the destination chain.

### Step 4: Mint USDC

Uses the attestation to call `receiveMessage` on Sei's MessageTransmitter contract, minting the equivalent USDC amount.

## Rate Limits

Circle's attestation service has a rate limit of **35 requests per second**. If exceeded, the service blocks requests for 5 minutes and returns HTTP 429.

The script includes built-in delays to respect these limits.

## Network Details

### Ethereum Sepolia (Source)

- **Domain ID**: 0
- **Chain ID**: 11155111
- **USDC Contract**: `0x1c7d4b196cb0c7b01d743fbc6116a902379c7238`
- **TokenMessenger**: `0x8fe6b999dc680ccfdd5bf7eb0974218be2542daa`

### Sei Testnet (Destination)

- **Domain ID**: 16
- **Chain ID**: 713715
- **MessageTransmitter**: `0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275`

## Dependencies

- **viem**: Ethereum client library for transaction handling
- **axios**: HTTP client for API requests
- **dotenv**: Environment variable management

## Learn More

- [Circle CCTP Documentation](https://developers.circle.com/cctp)
