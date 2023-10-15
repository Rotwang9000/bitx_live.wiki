To enable swapping of any tokens, we have created a smart contract which can exchange without ETH for gas.
This will be first launched on a mini-site, name to be set shortly.

---

## Bitxchange: Swap ERC20 Tokens for ETH with Zero Balance

### Introduction
Bitxchange is a smart contract that allows users to swap ERC20 tokens for ETH. The contract offers two modes of operation:

1. **Contract-Pays-Gas**: The contract pays for the gas fees, and users are charged a nominal fee for the service. The fee is deducted from the received ETH, allowing users to swap tokens even with zero ETH in their wallet.
2. **User-Pays-Gas**: Users pay for their own gas fees, offering more flexibility for smaller transactions.

### [🌟 90% of All Fees Go to $Bitx Token Stakers Automatically 🌟](https://token.bitx.cx)

### Fee Structure: "0.75% plus gas*"

#### Contract-Pays-Gas
In this mode, the contract pays for the gas fees. The fee structure is as follows:

- **Base Fee**: 0.75% of the swapped amount.
- **Gas Fee**: The contract covers the gas cost, which is then deducted from the received ETH.
- **Fee-Free Zone**: If the received ETH is between the minimum amount you specify (`minAmountOut`) and the expected amount, this portion is returned to you fee-free.
- **Bonus**: If the received ETH exceeds the expected amount, 60% of the excess is returned to the user fee-free, while the contract takes a 40% fee on the excess.

\* The gas fee is estimated and deducted from the minimum amount of ETH you specify you'd like to receive (`minAmountOut`).
