To enable swapping of any tokens, we have created a smart contract which can exchange without ETH for gas.
This will be first launched on a mini-site, name to be set shortly.

---

## Bitxchange: Swap ERC20 Tokens for ETH with Zero Balance

### Introduction
Bitxchange is a smart contract that allows users to swap ERC20 tokens for ETH. The contract offers two modes of operation:

1. **Contract-Pays-Gas**: The contract pays for the gas fees, and users are charged a nominal fee for the service. The fee is deducted from the received ETH, allowing users to swap tokens even with zero ETH in their wallet.
2. **User-Pays-Gas**: Users pay for their own gas fees, offering more flexibility for smaller transactions.

### [🌟 90% of Fees Go to $Bitx Token Stakers Automatically 🌟](https://token.bitx.cx)

### Fee Structure: "0.75% plus gas*"

#### Contract-Pays-Gas
In this mode, the contract pays for the gas fees. The fee structure is as follows:

- **Base Fee**: 0.75% of the swapped amount.
- **Gas Charge**: The contract covers the gas cost, which is then deducted from the received ETH (Not sent to $bitx stakers)
- **Fee-Free Zone**: If the received ETH is between the minimum amount you specify (`minAmountOut`) and the expected amount, this portion is returned to you fee-free.
- **Bonus**: If the received ETH exceeds the expected amount, 60% of the excess is returned to the user fee-free, while the contract takes a 40% fee on the excess.

\* The gas fee is estimated and deducted from the minimum amount of ETH you specify you'd like to receive (`minAmountOut`).

##### Why the Fee-Free Zone?
The Fee-Free Zone encourages users to set a lower `minAmountOut`, making the swap more likely to succeed when the contract is paying for gas. This benefits both the user and the contract, but does risk the swap being front-ran and a lower amount received.

##### Example 1: Swap Yields Expected Amount
Let's say you swap tokens and the expected ETH output is 1 ETH. You set `minAmountOut` to 0.95 ETH. The swap yields exactly 1 ETH:

- Base Fee: 0.0075 ETH (0.75% of 1 ETH)
- Fee-Free Zone: 0.05 ETH (1 ETH - 0.95 ETH)
- Total Fee: 0.0075 ETH (Base Fee)
- You receive: 0.9925 ETH (1 ETH - 0.0075 ETH)

##### Example 2: Swap Yields More Than Expected
You swap tokens and the expected ETH output is 1 ETH. You set `minAmountOut` to 0.95 ETH. The swap yields 1.1 ETH:

- Base Fee: 0.0075 ETH (0.75% of 1.1 ETH)
- Excess Amount: 0.1 ETH (1.1 ETH - 1 ETH expected)
- Bonus Fee on Excess: 0.04 ETH (40% of 0.1 ETH)
- Total Fee: 0.0475 ETH (Base Fee + Bonus Fee)
- You receive: 1.0525 ETH (1.1 ETH - 0.0475 ETH)

#### User-Pays-Gas
In this mode, users pay for their own gas fees. The fee structure is simpler:

- **Base Fee**: 0.75% of the swapped amount.

##### Example
If you swap tokens for 1 ETH:

- Base Fee: 0.0075 ETH (0.75% of 1 ETH)
- You receive: 0.9925 ETH (1 ETH - 0.0075 ETH)

