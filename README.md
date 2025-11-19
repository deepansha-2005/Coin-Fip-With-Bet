# Coin Flip With Bet

## Project Description
The Coin Flip With Bet contract provides a simple coin flipping game with betting functionality on the Stellar blockchain. It allows addresses to place bets on heads or tails with a specified amount, creating an immutable record of all bets placed. This blockchain-based approach ensures that bets cannot be tampered with and provides transparency for all participants. The contract is ideal for simple gambling applications or games where fairness and verifiability are important.

This contract demonstrates how blockchain technology can ensure fairness in gaming and betting applications. By recording all bets on the blockchain, the contract provides complete transparency and prevents any manipulation of results. The immutable nature of blockchain records means that once a bet is placed, it cannot be altered or disputed, providing trust and security for all participants. This makes it perfect for educational purposes, gaming platforms, or any application requiring provably fair betting.

**Key Benefits:**
- **Provably Fair**: All bets are recorded on-chain and cannot be manipulated
- **Transparency**: Complete betting history is publicly verifiable
- **Trustless System**: No need to trust a central authority for fairness
- **Immutable Records**: Once placed, bets cannot be altered or deleted
- **Low Fees**: Minimal transaction costs compared to traditional betting platforms
- **Global Access**: Available to anyone with internet access

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CCSBZNLEMNG6AAMSYEYOTXQQ6INSVUCWBLBVJTV3WGILCC4CULUGDBTU`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CCSBZNLEMNG6AAMSYEYOTXQQ6INSVUCWBLBVJTV3WGILCC4CULUGDBTU](https://stellar.expert/explorer/testnet/contract/CCSBZNLEMNG6AAMSYEYOTXQQ6INSVUCWBLBVJTV3WGILCC4CULUGDBTU)

## Features
- Simple getter function to retrieve bet information
- Simple setter function to place bets
- Basic storage model using address-to-bet mapping
- Minimal, gas-efficient logic

## Functions
- `place_bet(address, bet, amount)` - Places a bet for an address (bet: true for heads, false for tails)
- `get_bet(address)` - Returns the bet information (bet choice and amount) for an address

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-7.wasm \
  --source-account alice \
  --network testnet \
  --alias project-7
```


