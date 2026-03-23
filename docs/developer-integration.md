# Developer Integration Guide

## Integrating Catamaran Swaps

### Contract Interaction
```clarity
;; Create a new swap
(contract-call? .catamaran-swaps create-swap
  u1000000 ;; amount in micro-STX
  (buff 32) ;; hash of the secret
  u144 ;; timeout in blocks
  'SP... ;; counterparty address
)
```

### Completing a Swap
```clarity
(contract-call? .catamaran-swaps submit-swap
  u1 ;; swap-id
  (buff 32) ;; preimage (secret)
)
```

### API Integration
Use the Stacks API to monitor swap events and automate the swap process.
