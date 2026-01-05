# Auction Smart Contract Architecture

## System Design

### Contract Flow

```
┌─────────────────────────────────────────────┐
│  Contract Deployment (Constructor)          │
│  - Initialize beneficiary (contract owner)  │
│  - Create 3 empty items (0, 1, 2)          │
└─────────────┬───────────────────────────────┘
              │
              ├──► PHASE 1: Registration
              │    └─► register() function
              │        └─► Bidders join (max 4)
              │            └─► Each gets 5 tokens
              │
              ├──► PHASE 2: Bidding
              │    └─► bid(itemId, count) function
              │        └─► Validate bid
              │        └─► Deduct tokens
              │        └─► Record bid
              │
              └──► PHASE 3: Reveal Winners
                   └─► revealWinners() function (onlyOwner)
                       └─► Select random winner per item
                           └─► Assign addresses to winners array
```

## Data Model

### Structures

```solidity
struct Item {
    uint itemId;           // 0, 1, or 2
    uint[] itemTokens;     // Array of bidder IDs
}

struct Person {
    uint remainingTokens;  // 5 initially, decreases with bids
    uint personId;         // 0, 1, 2, or 3
    address addr;          // Ethereum address
}
```

### State Variables

```
bidders              → Array of Person structs[1]
items                → Array of Item structs[2]
winners              → Addresses of winners[2]
tokenDetails[address]   → Quick lookup: address → Person
beneficiary             → Owner address
bidderCount             → Counter (0-4)
```

## Function Interactions

### Registration Flow
```
User calls register()
    ↓
Check if bidderCount < 4
    ↓
Create Person struct with:
  - personId = bidderCount
  - addr = msg.sender
  - remainingTokens = 5
    ↓
Store in bidders array
    ↓
Store in tokenDetails mapping
    ↓
Increment bidderCount
```

### Bidding Flow
```
User calls bid(_itemId, _count)
    ↓
VALIDATION:
  - Check: remainingTokens >= _count ✓
  - Check: remainingTokens > 0 ✓
  - Check: _itemId <= 2 ✓
    ↓
EXECUTION:
  - Calculate: balance = remainingTokens - _count
  - Update: remainingTokens = balance
  - Add: bidder ID to items[_itemId].itemTokens
```

## Gas Optimization Notes

- Using fixed-size arrays instead of mappings for items/bidders
- Storing personId to avoid mapping lookups
- Single require statements where possible
- Array push is O(n) but acceptable for small item counts

## Security Considerations

### Implemented
- Input validation on bids
- Owner-only access for winner revelation
- Check-Effects-Interaction pattern partially followed

### Missing (for production)
- Reentrancy guards
- Safe math (SafeMath library)
- Better randomization
- Event logging