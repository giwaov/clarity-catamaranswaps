# Atomic Swap Tutorial with Catamaran Swaps

## What is an Atomic Swap?

An atomic swap is a peer-to-peer exchange of cryptocurrencies between different blockchains without requiring a trusted third party.

## How It Works

### Step 1: Seller Creates Swap
The seller creates a swap offer with hash-locked time contract.

### Step 2: Buyer Sends BTC
The buyer sends BTC to the HTLC address.

### Step 3: Seller Reveals Secret
Seller reveals the secret to claim BTC and release tokens to buyer.

### Step 4: Settlement
Both parties receive their tokens atomically.

## Security Properties

- **Atomicity**: Either both parties get their tokens, or neither does
- **Trustless**: No third party needed
- **Timeout**: If swap is not completed, funds are returned
- **Hash-Locked**: Secret ensures both sides settle simultaneously

## Supported Pairs

- STX/BTC
- SIP-010 tokens/BTC
- xBTC/BTC
