# Uniswap V3 Core Functionality Testing and Learning

This project deeply learns and tests the core functionalities of Uniswap V3 by forking the mainnet test environment, including key components such as Factory, Flash Swap, Liquidity Management, Spot Price, Swap, and TWAP.

## 📖 Project Overview

This codebase contains a series of test contracts for Uniswap V3's core functionalities, aiming to help developers gain an in-depth understanding of Uniswap V3's internal mechanisms and implementation principles. Each test module provides detailed testing and implementation for specific features.

## 🧪 Test Modules

### 1. Factory Tests (`UniswapV3FactoryTest.sol`)

- Test functionality to get existing pool addresses
- Test creating new pools
- Verify pool parameter correctness (token0/token1 ordering, fee tiers, etc.)

### 2. Flash Swap Tests (`UniswapV3FlashTest.sol`)

- Implement and test flash loan functionality
- Handle flash loan callback functions
- Calculate and pay flash loan fees

### 3. Liquidity Management Tests (`UniswapV3LiquidityTest.sol`)

- Test creating new liquidity positions (mint)
- Test adding liquidity (increaseLiquidity)
- Test removing liquidity (decreaseLiquidity)
- Test collecting fees (collect)

### 4. Spot Price Calculation Tests (`UniswapV3SpotPriceTest.sol`)

- Calculate spot price through sqrtPriceX96
- Use FullMath library for precise calculations
- Handle price calculations for tokens with different decimals

### 5. Swap Functionality Tests (`UniswapV3SwapTest.sol`)

- Test single-path swaps (exactInputSingle / exactOutputSingle)
- Test multi-path swaps (exactInput / exactOutput)
- Handle swaps for tokens with different decimals

### 6. TWAP Oracle (`UniswapV3Twap.sol`)

- Implement time-weighted average price calculations
- Use Uniswap V3's observation data
- Provide reliable price oracle functionality

## 🛠 Installation & Usage

### Prerequisites

- [Foundry](https://getfoundry.sh/)
- [Node.js](https://nodejs.org/) (optional)

### Installation Steps

1. Clone the project:

```bash
git clone https://github.com/williamhjc/foundry-fork-test-uniswapV3.git
cd uniswap-v3-learning
```

1. Install dependencies:

```bash
forge install
```

1. Run tests:

```bash
forge test --fork-url $FORK_URL -vvv
```

1. Run specific test modules:

```bash
forge test --match-test test_xxx --fork-url $FORK_URL -vvv
```

## 📚 Learning Points

Through this project, you will learn:

1. **Uniswap V3 Core Concepts**: Ticks, liquidity positions, fee tiers, etc.
2. **Factory Pattern**: How to create and manage pools
3. **Flash Loan Mechanism**: Implementation of collateral-free loans
4. **Liquidity Management**: Adding, removing, and adjusting liquidity
5. **Price Calculations**: Deriving actual prices from sqrtPriceX96
6. **Swap Routing**: Implementation of single and multi-path swaps
7. **TWAP Oracle**: Calculation methods for time-weighted average prices

## 🔧 Tech Stack

- **Solidity**: 0.8.24
- **Forge**: Testing framework
- **Uniswap V3**: Core protocol

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://license/) file for details.

## 🤝 Contributing

Welcome to submit Issues and Pull Requests to improve this project.

## 📝 Acknowledgments

- Thanks to [Uniswap Labs](https://uniswap.org/) for providing an excellent decentralized trading protocol
- Thanks to the [Foundry](https://getfoundry.sh/) team for providing powerful development tools

## 📞 Contact

For questions or suggestions, please contact via GitHub Issues or Pull Requests.

------

**Note**: This project is for educational purposes only. The code has not been audited and should not be used directly in production environments.