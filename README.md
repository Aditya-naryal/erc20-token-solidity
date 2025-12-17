# ERC-20 Token on Ethereum (Sepolia)

This project demonstrates the creation and deployment of a custom ERC-20 token using Solidity and OpenZeppelin.  
The smart contract was deployed and verified on the Ethereum Sepolia testnet and interacted with using MetaMask and Remix.

---

🌐 Deployment Details

Network: Ethereum Sepolia Testnet

Contract Address: 0x7EEE44184F2Edabe7Cc3Fe79A623Df40A7466694

Explorer: https://sepolia.etherscan.io/

🔄 Token Operations Tested

Balance check using balanceOf

Token transfer using transfer

Wallet-to-wallet transfer verified on-chain

## 🚀 Features
- ERC-20 compliant token
- Fixed initial supply minted at deployment
- Secure implementation using OpenZeppelin
- Deployed and verified on Sepolia testnet
- Token transfers tested between wallets

---

## 🛠 Tech Stack
- Solidity ^0.8.20
- OpenZeppelin Contracts
- Remix IDE
- MetaMask
- Ethereum Sepolia Testnet

---

## 📜 Smart Contract
- **Token Name:** MyToken
- **Symbol:** MTK
- **Decimals:** 18
- **Initial Supply:** 1,000,000 MTK

```solidity
constructor(uint256 initialSupply) ERC20("MyToken", "MTK") {
    _mint(msg.sender, initialSupply * 10 ** decimals());
}


📌 How to Deploy

Open Remix IDE

Paste the contract code

Compile using Solidity 0.8.20

Deploy using Injected Provider (MetaMask)

Provide initial supply during deployment
