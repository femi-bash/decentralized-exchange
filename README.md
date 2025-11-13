# Clarity DEX

A high-performance, secure, and capital-efficient Automated Market Maker (AMM) protocol built for Stacks L2, enabling seamless DeFi operations on Bitcoin.

## Overview

Clarity DEX is a next-generation decentralized exchange protocol designed to deliver institutional-grade DeFi infrastructure on Stacks L2. The protocol implements advanced features including:

- Dynamic multi-pool liquidity aggregation
- Flash loan-powered atomic arbitrage
- Precision-optimized TWAP oracles
- Stake-weighted governance system
- Advanced slippage and price impact controls
- Yield farming with compound rewards

## Core Features

### Liquidity Pools

- **Pool Creation**: Users can create new liquidity pools for any valid token pair
- **Dynamic Fee Structure**: Default 0.3% fee with governance-adjustable rates
- **Capital Efficiency**: Optimized liquidity curves for better capital utilization
- **Price Impact Protection**: Built-in slippage controls and price impact limits

### Trading Functions

- **Single-Hop Swaps**: Direct token swaps within a single pool
- **Multi-Hop Routing**: Optimized path finding across multiple pools
- **Flash Swaps**: Atomic transactions with flash loan capabilities
- **Price Oracle Integration**: TWAP-based price feeds for external protocols

### Yield Farming

- **Reward Distribution**: Block-by-block reward accrual
- **Multiple Farms**: Support for multiple farming pools
- **Flexible Rewards**: Customizable reward rates and tokens
- **Compound Rewards**: Automatic reward reinvestment options

### Governance

- **Token-Based Voting**: Stake-weighted governance system
- **Vote Delegation**: Flexible delegation of voting power
- **Parameter Control**: Governance-controlled protocol parameters
- **Emergency Controls**: Safety mechanisms for risk management

## Technical Specifications

### Core Components

#### Fungible Token Trait

```clarity
(define-trait ft-trait
    (
        (transfer (uint principal principal (optional (buff 34))) (response bool uint))
        (get-balance (principal) (response uint uint))
        (get-total-supply () (response uint uint))
    )
)
```

#### Pool Structure

```clarity
{
    token-x: principal,
    token-y: principal,
    reserve-x: uint,
    reserve-y: uint,
    total-supply: uint,
    fee-rate: uint,
    last-block: uint,
    cumulative-fee-x: uint,
    cumulative-fee-y: uint,
    price-cumulative-last: uint,
    price-timestamp: uint,
    twap: uint
}
```

### Key Parameters

- `FEE_DENOMINATOR`: 10000 (Basis points calculation)
- `INITIAL_LIQUIDITY_TOKENS`: 1000 (Minimum liquidity requirement)
- `MAX_PRICE_IMPACT`: 200 (2% maximum price impact)
- `FLASH_LOAN_FEE`: 10 (0.1% flash loan fee)
- `ORACLE_VALIDITY_PERIOD`: 150 blocks (~25 minutes)

## Integration Guide

### Creating a Liquidity Pool

```clarity
(contract-call? .clarity-dex create-pool
    token-x
    token-y
    initial-x-amount
    initial-y-amount)
```

### Executing a Swap

```clarity
(contract-call? .clarity-dex swap-exact-x-for-y
    pool-id
    token-x
    token-y
    amount-x
    min-y)
```

### Providing Liquidity

```clarity
(contract-call? .clarity-dex add-liquidity
    pool-id
    token-x
    token-y
    amount-x
    amount-y
    min-shares)
```

### Flash Loan Integration

```clarity
(contract-call? .clarity-dex flash-swap
    pool-id
    token-x
    token-y
    amount-x
    callback-contract)
```

## Security Features

- Row-level security for all data maps
- Comprehensive error handling
- Flash loan safety checks
- Price manipulation resistance
- Emergency shutdown capability
- Governance-controlled parameters

## Error Codes

| Code | Description              |
| ---- | ------------------------ |
| 1000 | Not authorized           |
| 1001 | Insufficient balance     |
| 1002 | Pool already exists      |
| 1003 | Pool not found           |
| 1004 | Invalid pair             |
| 1005 | Zero liquidity           |
| 1006 | Price impact too high    |
| 1007 | Transaction expired      |
| 1008 | Minimum tokens not met   |
| 1009 | Flash loan failed        |
| 1010 | Oracle data stale        |
| 1011 | Slippage too high        |
| 1012 | Insufficient collateral  |
| 1013 | Invalid reward claim     |
| 1014 | Governance token not set |

## Governance

### Staking

Governance participants can stake tokens to gain voting power:

```clarity
(contract-call? .clarity-dex stake-governance
    token
    amount
    lock-blocks)
```

### Vote Delegation

Users can delegate their voting power:

```clarity
(contract-call? .clarity-dex delegate-votes
    delegate-to)
```

## Development and Testing

### Prerequisites

- Clarity language knowledge
- Understanding of AMM mechanics
- Familiarity with Stacks blockchain

### Testing Environment

- Use Clarinet for local testing
- Deploy to testnet for integration testing
- Comprehensive test suite provided

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting pull requests.
