# CreateOwnCrypto

Create your own cryptocurrency with **BunnyToken**! This project demonstrates how to build an ERC20 token using Solidity and OpenZeppelin.

## 🪙 Token Details
- **Name:** Bunny  
- **Symbol:** BUNNY  
- **Standard:** ERC20  
- **License:** MIT  
- **Compiler Version:** Solidity ^0.8.0  

---

## 🚀 Features
- Complies with the **ERC20** token standard.
- Built with the **OpenZeppelin** library for security and efficiency.
- Allows initial supply allocation during deployment.

---

## 🗺️ How it works

![BunnyToken from code to a token in your wallet](docs/diagrams/bunny-token.svg)

`BunnyToken` extends OpenZeppelin's `ERC20` with the name **Bunny** and the symbol **BUNNY**. The Truffle migration deploys it with an initial supply of 1,000,000 tokens, all minted to the deploying account (18 decimals, so 1,000,000 x 10^18 base units). From there, the standard ERC-20 functions apply: `transfer`, `approve`, `balanceOf`.

---

## 📦 Installation

### Prerequisites
Ensure you have the following installed:
- **Node.js** (v16.x or higher)
- **npm** (Node Package Manager)
- **Truffle** (Ethereum development environment) and **Ganache** for a local chain
- **Metamask** (optional, for testing on networks)

### Steps to Install
1. Clone the Repository:
   ```bash
   git clone https://github.com/MaryemHadjWannes/CreateOwnCrypto.git
   cd CreateOwnCrypto
   ```
2. Install Dependencies:
   ```bash
   cd contracts && npm install
   ```
