# Usage Guide

## Deployment Steps

### Step 1: Open Remix IDE
- Go to https://remix.ethereum.org

### Step 2: Create New File
1. Click "Create new file" icon
2. Name: `Auction_v2.sol`
3. Copy `Auction_v2.sol` content from this repository

### Step 3: Compile
1. Click "Solidity Compiler" in left sidebar
2. Select version: `0.4.17+commit`
3. Click "Compile"

### Step 4: Deploy
1. Click "Deploy & Run Transactions"
2. Select Environment: "Remix VM (Osaka)"
3. Click "Deploy"

## Function Usage

### register()
```
Purpose: Register a bidder in the auction
Returns: void
Call Type: Transaction (sends data to blockchain)

Example:
1. Click "register" button (red)
2. Click "transact"
3. Check "Transactions recorded" counter increases
```

### bid(uint _itemId, uint _count)
```
Purpose: Place a bid on an item
Parameters:
  - _itemId: Item ID (0, 1, or 2)
  - _count: Number of tokens to bid (1-5)
Returns: void
Call Type: Transaction

Example - Bid 2 tokens on item 0:
1. Click dropdown arrow on "bid" button
2. Enter _itemId: 0
3. Enter _count: 2
4. Click "transact"
```

### revealWinners()
```
Purpose: Reveal auction winners (Owner only)
Returns: void
Call Type: Transaction
Requires: msg.sender == beneficiary

Example:
1. Click "revealWinners" button (orange)
2. Click "transact"
3. Winners assigned to winners array
```

### beneficiary()
```
Purpose: Get contract owner address
Returns: address
Call Type: Call (read-only)

Example:
1. Click "beneficiary" button (blue)
2. View result below
```

### getPersonDetails(uint id)
```
Purpose: Get bidder information
Parameters:
  - id: Bidder ID (0-3)
Returns: (uint remainingTokens, uint personId, address addr)
Call Type: Call (read-only)

Example - Get bidder 0 details:
1. Click dropdown on "getPersonDetails" button
2. Enter id: 0
3. Click "call"
4. View (remainingTokens, personId, address)
```

### items(uint index)
```
Purpose: Get item information
Parameters:
  - index: Item index (0, 1, or 2)
Returns: (uint itemId, uint[] itemTokens)
Call Type: Call (read-only)

Example - Get item 0:
1. Click dropdown on "items" button
2. Enter index: 0
3. Click "call"
```

### winners(uint index)
```
Purpose: Get winner address for an item
Parameters:
  - index: Item index (0, 1, or 2)
Returns: address
Call Type: Call (read-only)

Example - Get winner of item 0:
1. Click dropdown on "winners" button
2. Enter index: 0
3. Click "call"
```

## Complete Auction Flow Example

### Step 1: Deploy Contract
- Open Remix → Create file → Copy Auction_v2.sol → Compile → Deploy

### Step 2: Register Bidders
```
User 1: Call register()
User 2: Call register()
User 3: Call register()
User 4: Call register()
```

### Step 3: Place Bids
```
User 1: bid(0, 2)  // Bid 2 tokens on item 0
User 2: bid(0, 3)  // Bid 3 tokens on item 0
User 1: bid(1, 1)  // Bid 1 token on item 1
User 3: bid(2, 2)  // Bid 2 tokens on item 2
```

### Step 4: Check Status
```
Call getPersonDetails(0)
Call items(0)
Call beneficiary()
```

### Step 5: Reveal Winners
```
Owner calls revealWinners()
```

### Step 6: Check Winners
```
Call winners(0)
Call winners(1)
Call winners(2)
```

## Error Messages & Fixes

| Error | Cause | Solution |
|-------|-------|----------|
| "Unable to compile" | Wrong Solidity version | Select 0.4.17+ compiler |
| "Transaction reverted" | Insufficient tokens | Check remainingTokens |
| "Transaction reverted" | Invalid item ID | Use itemId 0-2 only |
| "Access denied" | Not contract owner | Only beneficiary can reveal |

## Tips & Tricks

1. **Check Transactions** - Click "Transactions recorded" to see all calls
2. **Copy Address** - Click address to copy to clipboard
3. **Reset Contract** - Click "Reset State" to restart testing
4. **Switch Accounts** - Select different account to test multi-user scenarios
5. **View Logs** - Check console for transaction logs