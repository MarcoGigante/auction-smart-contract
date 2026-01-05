# Auction Smart Contract

A decentralized auction smart contract built on Solidity, implementing a token-based bidding system for multiple items.

## 📋 Overview

This project is an implementation of a blockchain-based auction system where:
- Multiple participants can register and receive bidding tokens
- Participants can place bids on different items using their tokens
- A random winner is selected for each item based on the bids received
- Only the contract owner can reveal the winners

**Blockchain**: Ethereum  
**Language**: Solidity 0.4.17+  
**Development Environment**: Remix IDE  

## Features

- **User Registration** - Register bidders and assign tokens
- **Token-Based Bidding** - Each bidder receives 5 tokens initially
- **Multiple Items** - Support for 3 auction items simultaneously
- **Bid Validation** - Prevents invalid bids (insufficient tokens, invalid item ID)
- **Winner Selection** - Pseudo-random winner selection for each item
- **Owner Control** - Only contract owner can reveal winners (onlyOwner modifier)

## 🏗️ Architecture

### Data Structures

**Item Structure**
- `itemId` - Unique identifier for the item
- `itemTokens` - Array of bidder IDs who placed bids on this item

**Person Structure**
- `remainingTokens` - Tokens left for the bidder to spend
- `personId` - Unique identifier for the person
- `addr` - Ethereum address of the bidder

### Key Mappings
- `tokenDetails[address]` - Maps address to Person struct
- `bidders[4]` - Array of registered bidders
- `items[3]` - Array of auction items
- `winners[3]` - Array storing winner addresses for each item

## Smart Contract Functions

### Constructor
Initializes the contract, setting the owner and 3 auction items.

### `register()`
- Registers a new bidder
- Assigns 5 tokens per bidder
- Maximum 4 bidders

### `bid(uint _itemId, uint _count)`
- Places a bid on an item
- Parameters:
  - `_itemId`: Item ID (0-2)
  - `_count`: Number of tokens to bid
- Validation: Checks token availability and item validity

### `revealWinners()`
- Called only by contract owner
- Selects random winners for each item with bids
- Uses block.number for pseudo-random generation

### `getPersonDetails(uint id)`
- Query function (read-only)
- Returns: (remainingTokens, personId, address)

## Project Structure

- `Auction_v1.sol` - Version 1 with Part 1 functionality (6 tasks)
- `Auction_v2.sol` - Complete version with Part 2 (7 tasks total)

## Getting Started

### Prerequisites
- Remix IDE (https://remix.ethereum.org)
- Solidity ^0.4.17
- Basic understanding of Ethereum and smart contracts

### Deployment

1. **Open Remix IDE**
   - Go to https://remix.ethereum.org

2. **Create New File**
   - Copy the content of `Auction_v2.sol`

3. **Compile**
   - Select Solidity Compiler 0.4.17
   - Click "Compile"

4. **Deploy**
   - Select "Remix VM (Localhost)" environment
   - Click "Deploy"

5. **Test Functions**
   - Call `register()` to add bidders
   - Call `bid(itemId, count)` to place bids
   - Call `revealWinners()` to select winners

## Testing

### Test Scenarios

1. **Register Multiple Bidders**
   ```
   Function: register()
   Expected: Each bidder receives 5 tokens
   ```

2. **Place Valid Bid**
   ```
   Function: bid(0, 2)
   Expected: 2 tokens deducted from bidder
   ```

3. **Prevent Over-Bidding**
   ```
   Function: bid(0, 6)
   Expected: Transaction reverts (insufficient tokens)
   ```

4. **Reveal Winners**
   ```
   Function: revealWinners()
   Expected: Winners assigned to each item with bids
   ```

### Using Remix Testing
- Deploy contract on Remix VM
- Use the Deploy & Run Transactions panel
- Call functions with test parameters
- View results in the console

## Implementation Details

### Part 1 - Core Functionality (6 Tasks)
1. Initialize beneficiary in constructor
2. Initialize auction items
3. Initialize bidder address during registration
4. Implement bid validation (3 checks)
5. Decrement remaining tokens on bid
6. Assign winners (random selection)

### Part 2 - Owner Control (1 Task)
7. Create `onlyOwner` modifier for winner revelation

## References

- [Solidity Documentation](https://solidity.readthedocs.io/en/v0.4.17/)
- [Remix IDE Documentation](https://remix-ide.readthedocs.io/)
- [Ethereum Smart Contracts](https://ethereum.org/en/developers/docs/smart-contracts/)

## Author

Developed as a capstone project for the **[Design and Develop a Smart Contract](https://www.coursera.org/learn/smarter-contracts/home/info)** course, part of the **[Blockchain Specialization](https://www.coursera.org/specializations/blockchain)** from the University at Buffalo, State University of New York on Coursera.