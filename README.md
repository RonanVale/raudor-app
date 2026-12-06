# Raudor Web3 Interface (`raudor-app`)

![Network](https://img.shields.io/badge/Network-Base%20Sepolia%20(84532)-0052FF?style=flat-square)
![Contract](https://img.shields.io/badge/Contract-Verified%20on%20BaseScan-22C55E?style=flat-square)
![Architecture](https://img.shields.io/badge/Frontend-Zero--Build%20Static%20Web3-D4AF37?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)

**Live Application:** [https://ronanvale.github.io/raudor-app/](https://ronanvale.github.io/raudor-app/)

A minimalist, zero-backend Web3 interface for interacting directly with the immutable **Raudor (`RDR`)** research registry and atomic royalty settlement protocol on the Base network.

---

## Key Capabilities

- **Live On-Chain Telemetry (Read-Only):** Queries circulating supply, cumulative permanent burns, gross protocol volume, and registered modules directly via Base Sepolia RPC without requiring wallet connection.
- **One-Click Atomic 90 / 5 / 5 Settlement:** Executes `purchaseAccess()` in a single transaction—eliminating separate ERC-20 `approve()` steps while enforcing 90% creator royalties, 5% permanent supply burn, and 5% protocol audit reserve on-chain.
- **Permissionless Module Publishing:** Enables quantitative researchers to register new analytical modules (`registerWork()`) with immutable pricing and automatic creator entitlement.
- **Native Wallet Ergonomics:** Automatic Base Sepolia (`84532`) network switching, one-click `RDR` token import to MetaMask, and human-readable custom error decoding.

---

## Verified Contract Binding

| Parameter | Value |
| :--- | :--- |
| **Network** | Base Sepolia Testnet (`Chain ID: 84532`) |
| **RPC Endpoint** | `https://sepolia.base.org` |
| **Contract Address** | [`0xbBd90914ce3059A00495f56Ec1914082eA3754ad`](https://sepolia.basescan.org/address/0xbBd90914ce3059A00495f56Ec1914082eA3754ad#code) |
| **Verification Status** | Verified Source & ABI on BaseScan ✓ |

---

## Testing Guide (Base Sepolia)

1. Open the live interface at [ronanvale.github.io/raudor-app](https://ronanvale.github.io/raudor-app/).
2. Click **Connect Wallet** to connect MetaMask and switch automatically to **Base Sepolia (`84532`)**.
3. Click **`+ Add RDR`** to display your `RDR` balance in MetaMask.
4. **As a Researcher:** Submit a module title, access URI (`ipfs://` or `https://`), and license price in `RDR` via the *Publish New Quantitative Module* panel.
5. **As a Buyer:** Connect a separate wallet holding Base Sepolia ETH (for gas) and `RDR`, then click **Unlock Permanent Access** to verify instant entitlement and the live 5% supply burn.

*(Note: The smart contract enforces `SelfPurchaseNotAllowed()`, preventing creators from purchasing their own modules.)*

---

## Technical Architecture

- **Zero-Build Static Design:** Built as a single auditable `index.html` using vanilla HTML/CSS/JavaScript and `ethers.js v6.13.4`.
- **Censorship-Resistant Hosting:** Served statically via GitHub Pages with zero proprietary APIs, trackers, or custodial databases. Every state change settles strictly on-chain.

---

## Raudor Ecosystem

- **Litepaper v1.0:** [RonanVale/raudor-litepaper](https://github.com/RonanVale/raudor-litepaper)
- **Smart Contracts:** [RonanVale/raudor-contracts](https://github.com/RonanVale/raudor-contracts)
- **Verified Explorer:** [BaseScan Sepolia](https://sepolia.basescan.org/address/0xbBd90914ce3059A00495f56Ec1914082eA3754ad#code)

## License

MIT
