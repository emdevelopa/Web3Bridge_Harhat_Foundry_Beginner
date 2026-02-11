cat > README.md << 'EOF'
# Web3Bridge Hardhat & Foundry Beginner Guide

A comprehensive guide demonstrating smart contract deployment using both **Hardhat** and **Foundry** on **Arc Testnet** and **Lisk Sepolia**.

## 📚 Project Overview

This repository contains a simple `Owner` contract deployed using two popular Ethereum development frameworks:
- **Foundry** - A blazing fast, portable and modular toolkit for Ethereum application development
- **Hardhat** - A development environment for Ethereum software

### Deployed Networks
- ✅ **Arc Testnet** (Chain ID: 5042002)
- ✅ **Lisk Sepolia** (Chain ID: 4202)

---

## 📁 Repository Structure
```
Web3Bridge_Hardhat_Foundry_Beginner/
├── owner_foundry/          # Foundry implementation
│   ├── src/
│   │   └── Owner.sol
│   ├── script/
│   │   └── Owner.s.sol
│   ├── test/
│   ├── foundry.toml
│   └── .env.example
├── owner_hardhat/          # Hardhat implementation
│   ├── contracts/
│   │   └── Owner.sol
│   ├── ignition/
│   │   └── modules/
│   │       └── Owner.ts
│   ├── hardhat.config.ts
│   └── .env.example
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Git
- A wallet with testnet tokens

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/Web3Bridge_Hardhat_Foundry_Beginner.git
cd Web3Bridge_Hardhat_Foundry_Beginner
```

2. **Set up Foundry**
```bash
cd owner_foundry
forge install
cp .env.example .env
# Edit .env with your private key and RPC URLs
```

3. **Set up Hardhat**
```bash
cd ../owner_hardhat
npm install
cp .env.example .env
# Edit .env with your private key and RPC URLs
```

---

## 🔧 Environment Setup

Create a `.env` file in both `owner_foundry` and `owner_hardhat` directories:
```bash
ARC_TESTNET_RPC_URL=https://rpc.testnet.arc.network
LISK_SEPOLIA_RPC_URL=https://rpc.sepolia-api.lisk.com
LISK_MAINNET_RPC_URL=https://rpc.api.lisk.com
PRIVATE_KEY=your_private_key_here
```

⚠️ **Never commit your `.env` file to version control!**

---

## 🔨 Foundry Deployment

### Arc Testnet

**Deploy:**
```bash
cd owner_foundry
source .env

forge script script/Owner.s.sol:OwnerScript \
  --rpc-url $ARC_TESTNET_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast
```

**Verify:**
```bash
forge verify-contract <CONTRACT_ADDRESS> \
  src/Owner.sol:Owner \
  --rpc-url https://rpc.testnet.arc.network \
  --chain-id 5042002 \
  --watch
```

**Example Deployment:**
- Contract: [`0x35Adf64d5F17863CCa7CcBA164B307e85Bf044f4`](https://testnet.arcscan.app/address/0x35Adf64d5F17863CCa7CcBA164B307e85Bf044f4)

### Lisk Sepolia

**Deploy & Verify:**
```bash
forge script script/Owner.s.sol:OwnerScript \
  --rpc-url $LISK_SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast \
  --verify \
  --verifier blockscout \
  --verifier-url https://sepolia-blockscout.lisk.com/api \
  --chain-id 4202
```

---

## 🎯 Hardhat Deployment

### Arc Testnet

**Deploy:**
```bash
cd owner_hardhat
npx hardhat ignition deploy ignition/modules/Owner.ts --network arcTestnet
```

**Verify:**
```bash
npx hardhat verify --network arcTestnet <CONTRACT_ADDRESS>
```

**Example Deployment:**
- Contract: [`0xB13dA0219aE6F26f1d42F57B38f59C099fAB9a61`](https://testnet.arcscan.app/address/0xB13dA0219aE6F26f1d42F57B38f59C099fAB9a61#code)

### Lisk Sepolia

**Deploy:**
```bash
npx hardhat ignition deploy ignition/modules/Owner.ts --network liskSepolia
```

**Verify:**
```bash
npx hardhat verify --network liskSepolia <CONTRACT_ADDRESS>
```

**Example Deployment:**
- Contract: [`0xB13dA0219aE6F26f1d42F57B38f59C099fAB9a61`](https://sepolia-blockscout.lisk.com/address/0xB13dA0219aE6F26f1d42F57B38f59C099fAB9a61#code)
 

## 🌐 Network Information

### Arc Testnet
- **RPC URL:** `https://rpc.testnet.arc.network`
- **Chain ID:** `5042002`
- **Currency:** USDC (native gas token)
- **Explorer:** https://testnet.arcscan.app
- **Faucet:** https://faucet.circle.com

### Lisk Sepolia
- **RPC URL:** `https://rpc.sepolia-api.lisk.com`
- **Chain ID:** `4202`
- **Currency:** ETH
- **Explorer:** https://sepolia-blockscout.lisk.com
- **Bridge:** https://sepolia-bridge.lisk.com

 

---

## 🛠️ Useful Commands

### Foundry
```bash
# Compile contracts
forge build

# Run tests
forge test

# Format code
forge fmt

# Gas report
forge test --gas-report
```

### Hardhat
```bash
# Compile contracts
npx hardhat compile

# Run tests
npx hardhat test

# Clean artifacts
npx hardhat clean

# List networks
npx hardhat verify --list-networks
```

 
 

Made with by emdevelopa(SOLO_DEV)