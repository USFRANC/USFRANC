**USFranc (USFF) Cross-Chain Bridge & Decentralized Exchange (DEX) Architecture**

**Technical White Paper Documentation (v1.0 — Testnet Verified)**

**Executive Summary**

To enable seamless decentralized trading, DeFi composability, and global liquidity for **USFranc (USFF)**—an independent UTXO-based Layer-1 Proof-of-Work blockchain—the USFranc ecosystem implements a **1:1 collateralized Lock-and-Mint Cross-Chain Bridge** paired with an **EVM-compatible Wrapped Token (wUSFF / testnet zUSFF)** and **Automated Market Maker (AMM) Liquidity Pools** (Uniswap / PancakeSwap).

This architecture follows the established industry standard used by Wrapped Bitcoin (wBTC) and Wrapped Litecoin (wLTC), allowing users to trade USFF on mainstream EVM decentralized exchanges while maintaining strict 1:1 backing with native USFF locked on the USFranc Layer-1 blockchain.

**1\. Underlying Layer-1 Foundation (USFF)**

- **Architecture:** Independent Layer-1 UTXO blockchain (derived from Litecoin/Bitcoin Core 0.21.2.2).
- **Consensus:** Scrypt Proof-of-Work ($N=1024,r=1,p=1$), 150-second target block time, difficulty retargeting every 2,016 blocks.
- **Supply & Precision:** Fixed supply of **90,000,000,000 USFF** (100% issued at Block 1, zero ongoing inflation), **8 decimal places** (1 USFF = 100,000,000 base units).
- **Network Fee Split:** Consensus-enforced 60% miner / 40% main wallet fee split from Block 2 onward.

**2\. Wrapped Token Smart Contract (WrappedUSFranc.sol)**

To represent native USFF on EVM networks (Ethereum, Base, BNB Smart Chain, Polygon, Arbitrum), the ecosystem deploys an OpenZeppelin-based ERC-20 smart contract (WrappedUSFranc.sol):

- **1:1 Decimal Parity:** Configured with **8 decimals** (decimals() == 8) to match native USFF base units exactly, eliminating rounding discrepancies between chains.
- **Strict Collateralization Invariant:  
  **$\text{Total Supply}\left(\text{Wrapped USFF}\right) \le \text{Locked Native USFF in Bridge Vault}$
- **Replay-Protected Minting (mint):**
  - Restricted exclusively to the authorized bridge operator via the onlyBridge modifier.
  - Records keccak256(usffTxId) in an on-chain processedUsffTxs mapping, guaranteeing that no Layer-1 deposit transaction can ever be minted more than once.
  - Emits MintedFromUSFF(to, amount, usffTxId) for public on-chain auditability.
- **Permissionless Unwrapping (unwrap):**
  - Any token holder may call unwrap(amount, usffAddress) directly from their EVM wallet (e.g., MetaMask).
  - Permanently burns the specified wrapped tokens on the EVM chain and emits UnwrapRequested(from, amount, usffAddress) to trigger native USFF release on Layer-1.
- **Administrative Control:** Uses OpenZeppelin Ownable for bridge operator key rotation (setBridge).

**3\. Bridge Infrastructure (Django + PostgreSQL + Relayer)**

The bridge backend is implemented as a fully environment-driven (.env) **Python Django + PostgreSQL** service running alongside a dedicated usfrancd full node:

**3.1 Database Schema (PostgreSQL)**

- **DepositAddress:** Maps each user's EVM wallet (0x...) to a unique, dedicated USFF deposit address generated inside the node's bridge_vault wallet.
- **WrapTransaction:** Immutable audit log of every Layer-1 deposit (usff_txid), recipient EVM address, amount in base units, and corresponding EVM mint transaction hash.
- **UnwrapTransaction:** Immutable audit log of every EVM burn (evm_txhash, log_index), destination USFF address, amount, and Layer-1 payout transaction ID.
- **BridgeState:** Persists the last scanned EVM block height to ensure reliable crash recovery without missed or duplicated events.

**3.2 Two-Way Relayer Engine (manage.py run_relayer)**

1. **Wrap Flow (USFF → Wrapped USFF):**
   - Polls the local usfrancd node via JSON-RPC (listtransactions) for incoming deposits to registered DepositAddress entries.
   - Waits until deposits reach the configured MIN_USFF_CONFIRMATIONS threshold.
   - Verifies non-existence in both PostgreSQL and on-chain processedUsffTxs, then signs and broadcasts mint() on the EVM network.
2. **Unwrap Flow (Wrapped USFF → USFF):**
   - Scans the EVM contract for UnwrapRequested logs with a configurable finality buffer (EVM_BLOCK_LAG) to prevent chain-reorganization issues.
   - Validates the destination USFF address directly against usfrancd (validateaddress) prior to payout.
   - Releases the exact 1:1 native USFF amount from bridge_vault via sendtoaddress and records the payout in PostgreSQL.

**3.3 Bridge Web Interface & REST API**

- **MetaMask Integration:** Automatically detects account switches (accountsChanged) and network switches (chainChanged).
- **Wrap Interface:** Generates and displays each user's personal USFF deposit address (POST /api/deposit-address).
- **Unwrap Interface:** Displays live wrapped token balance, validates destination USFF addresses (POST /api/validate-usff), and executes unwrap() directly via MetaMask without requiring developer tools.
- **Live Activity Feed:** Displays per-wallet wrap and unwrap history with block explorer links (GET /api/history/&lt;evm_address&gt;).

**4\. DEX Liquidity & Market Price Discovery**

- **AMM Liquidity Pools:** Wrapped USFF is paired with stablecoins (e.g., USDC / USDT) in decentralized liquidity pools on **Uniswap** (and compatible EVM DEXs).
- **Decentralized Price Discovery:** Initial pool ratios establish the starting price; subsequent buys and sells adjust the exchange rate automatically via the AMM invariant while liquidity providers earn swap fees.
- **Custody Separation:** Native USFF never enters the DEX; it remains locked in the Layer-1 bridge_vault as 1:1 reserve backing for all wrapped tokens in circulation (both inside liquidity pools and in user wallets). Users may hold and trade wrapped USFF indefinitely in standard EVM wallets without needing a native USFF wallet, or unwrap to native USFF at any time.

**5\. End-to-End Testnet Verification**

The complete lifecycle has been deployed and verified end-to-end across **USFranc Testnet** and **Ethereum Sepolia (Chain ID 11155111)**:

1. **Contract Deployment:** Deployed WrappedUSFranc (zUSFF) to Sepolia at 0xf92DE4088b4943D56Bdfc9e536fDe3D87B2bFD19.
2. **Automated Wrap:** Sent 20,000,000,000 USFF from USFrancMainWallet to bridge_vault; the relayer automatically detected the confirmed deposit and minted 20,000,000,000 zUSFF on Sepolia.
3. **DEX Pool & Cross-Wallet Trading:** Created a zUSFF / USDC liquidity pool on Uniswap Sepolia and executed live swaps from an independent buyer wallet.
4. **Automated Unwrap & Re-Wrap:** Executed live unwrap() burns from the buyer wallet and verified automatic 1:1 release of native USFF from bridge_vault on USFranc Testnet, followed by a full re-wrap through the Django + PostgreSQL Bridge Web UI.

**6\. Mainnet Production Security Roadmap**

Prior to mainnet deployment, the following production hardening controls are scheduled:

1. **Multisig Governance:** Transfer smart contract owner privileges to a hardware-backed **Safe (Gnosis Safe)** multisig.
2. **Circuit Breakers & Rate Limits:** Add an emergency pause() mechanism and per-transaction / daily mint caps to WrappedUSFranc.sol.
3. **Hot/Cold Vault Segregation:** Maintain the majority of locked USFF reserves in offline cold storage, keeping only daily liquidity in the hot bridge_vault.
4. **Contract Verification & Public Proof-of-Reserves:** Publish verified smart contract source code on block explorers and expose real-time on-chain Proof-of-Reserves (Locked USFF == Wrapped Total Supply) on the Bridge Web UI.