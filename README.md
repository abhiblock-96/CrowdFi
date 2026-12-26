<a id="top"></a>

<div align="center">

# CrowdFi

**All-or-nothing crowdfunding on Ethereum. No middleman holds the money.**

[![CI](https://github.com/abhiblock-96/CrowdFi/actions/workflows/test.yml/badge.svg)](https://github.com/abhiblock-96/CrowdFi/actions/workflows/test.yml)
![Solidity](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white)
![Foundry](https://img.shields.io/badge/Built%20with-Foundry-orange)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Network](https://img.shields.io/badge/Network-Sepolia-6f42c1)
![License](https://img.shields.io/badge/License-MIT-green)

[View contract](https://sepolia.etherscan.io/address/0x00C4F1e5169D84Bf0ac772cAE48aaa1e469c50EE) · [Quick start](#getting-started) · [Report a bug](https://github.com/abhiblock-96/CrowdFi/issues) · [Request a feature](https://github.com/abhiblock-96/CrowdFi/issues)

</div>

<!-- Add a screenshot or GIF of the app here, for example:
![CrowdFi app](docs-assets/screenshot.png)
-->

<details>
<summary><b>Table of contents</b></summary>

- [About](#about)
- [Features](#features)
- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Contract reference](#contract-reference)
- [Security](#security)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Testing](#testing)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

</details>

## About

Traditional crowdfunding asks backers to trust a platform with their money. CrowdFi puts that rule in a smart contract: the creator is paid only if the target is reached by the deadline, and otherwise every contributor can take their ETH back.

| Layer | Technology |
|---|---|
| Smart contract | Solidity, OpenZeppelin |
| Tooling and tests | Foundry, GitHub Actions |
| Frontend | React 19, Vite, Tailwind CSS 4 |
| Blockchain client | ethers v6 |

## Features

**Smart contract**
- Campaigns lasting 1 to 365 days with a custom ETH target
- Status computed from on-chain state, so no upkeep transactions are needed
- Withdrawals for successful campaigns and individual refunds for failed ones
- Cancellation by the creator, only before the first contribution
- Custom errors and events for efficient reverts and frontend integration

**Web app**
- Wallet connection with automatic Sepolia network switching
- Search, status filters and sorting
- "My Activity" view for campaigns you created or backed
- Per-campaign recent activity and readable error messages
- Read-only browsing without a connected wallet

## How It Works

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: createCampaign
    ACTIVE --> CANCELLED: cancelCampaign (nothing raised)
    ACTIVE --> SUCCESSFUL: deadline passed, target met
    ACTIVE --> FAILED: deadline passed, target not met
    SUCCESSFUL --> WITHDRAWN: withdraw
    FAILED --> FAILED: refund
```

A campaign stays `ACTIVE` until its deadline, even after reaching the target, and can be funded beyond it. Creators cannot fund their own campaigns.

## Architecture

```mermaid
flowchart LR
    U[User] --> A[React app]
    A -->|signed transactions| W[Browser wallet]
    W --> C[CrowdFunding contract]
    A -->|reads and events| R[Sepolia RPC]
    R --> C
```

## Contract Reference

| Function | Who can call | Description |
|---|---|---|
| `createCampaign(title, targetWei, durationDays)` | Anyone | Creates a campaign and returns its ID |
| `fund(campaignId)` | Anyone except the creator | Contributes ETH to an active campaign |
| `cancelCampaign(campaignId)` | Creator | Cancels an active campaign with no funds |
| `withdraw(campaignId)` | Creator | Withdraws the funds of a successful campaign |
| `refund(campaignId)` | Contributor | Returns the caller's contribution to a failed campaign |

**Views:** `getCampaign`, `getCampaignDetails`, `getCampaignIdList`, `totalCampaigns`, `getRaisedAmount`, `getContribution(contributor, campaignId)`

**Events:** `CampaignCreated`, `CampaignFunded`, `CampaignCancelled`, `Refunded`, `WithdrawSuccessfull`

## Security

- `ReentrancyGuard` on `withdraw` and `refund`
- Checks-Effects-Interactions ordering
- Pull-based refunds, so the contract never loops over contributors
- Plain ETH transfers and unknown calls are rejected

> This project has not been professionally audited. Do not use it with real funds without an independent review.

## Getting Started

### Prerequisites
- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- Node.js 18 or later and npm
- A browser wallet such as MetaMask or Rabby, with Sepolia ETH

### Contracts

```bash
git clone --recurse-submodules https://github.com/abhiblock-96/CrowdFi.git
cd CrowdFi
forge build
forge test
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

To override the defaults, create `frontend/.env`:

```env
VITE_CONTRACT_ADDRESS=0xYourContractAddress
VITE_RPC_URL=https://your-sepolia-rpc
VITE_CHAIN_ID=11155111
```

The app is built for Sepolia. Using another network also requires updating the network name and explorer URL in `frontend/src/lib/contract.js`.

## Deployment

1. Create a `.env` file in the project root:

   ```env
   SEPOLIA_RPC_URL=
   ETHERSCAN_API_KEY=
   ```

2. Import your deployer key into Foundry's encrypted keystore. The Makefile expects the account name `testaccount`.

   ```bash
   cast wallet import testaccount --interactive
   ```

3. Deploy and verify:

   ```bash
   make deploy
   ```

## Testing

Unit and fuzz tests are included, with 1,000 runs per fuzz test. Once `.env` exists, you can run each suite separately:

```bash
make unit
make fuzz
```

GitHub Actions checks formatting, builds the contracts and runs the tests on every push and pull request.

## Project Structure

```text
CrowdFi/
├── src/          CrowdFunding.sol
├── script/       Deployment script
├── test/         Unit and fuzz tests, helpers, mocks
├── frontend/     React web app
├── artifacts/    Compiled contract artifacts
├── Makefile
└── foundry.toml
```

## Known Limitations

- The app loads campaigns one by one, which will slow down as their number grows.
- Activity history covers only about the last 4,500 blocks.

## Roadmap

- [ ] ERC-20 contributions
- [ ] Milestone-based fund release
- [ ] Campaign categories and IPFS images
- [ ] Pagination and The Graph indexing

## Contributing

Contributions are welcome.

1. Fork the repository and create a branch for your change.
2. Add or update tests.
3. Run `forge fmt` and `forge test`.
4. Open a pull request describing what changed and why.

## Author

Abhishek Maurya ([@abhiblock-96](https://github.com/abhiblock-96))

## License

MIT

<p align="right"><a href="#top">Back to top</a></p>
