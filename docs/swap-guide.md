# Catamaran Swaps Guide

## What are Catamaran Swaps?
Catamaran Swaps enable trustless atomic swaps between different blockchain assets using hash time-locked contracts (HTLCs).

## Supported Swap Types
- STX <-> BTC
- STX <-> SIP-010 tokens
- SIP-010 <-> SIP-010 tokens

## How It Works
1. Creator initiates swap with a hash lock
2. Counterparty verifies terms on-chain
3. Creator reveals the preimage to complete
4. If timeout expires, funds are refunded

## Security
- Trustless: no intermediary needed
- Atomic: either both sides complete or neither does
- Time-locked: automatic refund after expiry
