# QIE Blockchain

**QIE (pronounced "chie") is a digital trust and economic ecosystem that owns its blockchain infrastructure.** It is an EVM-compatible Layer 1 built on the Cosmos SDK and CometBFT, with chain ID `qie_1990-1` (EVM chain ID 1990).

> **Developers and investors: the canonical home of the active QIE repositories is [github.com/qieadmin](https://github.com/qieadmin).** The QIE Blockchain source code, the v7 mainnet node releases, DevStation and the SDKs are published there. All official public repositories are linked below.

## Ecosystem architecture

```mermaid
flowchart TD
    L1["QIE Blockchain: EVM-compatible Layer 1<br/>Cosmos SDK + CometBFT · qie_1990-1 · EVM chain ID 1990"]
    L1 --> ID["QIE ID<br/>Verify"]
    L1 --> W["QIE Wallet<br/>Transact"]
    L1 --> OW["OctopusWork<br/>Work"]
    L1 --> INF["Shared infrastructure"]
    INF --> DEX["QIEDEX"]
    INF --> LEND["QIELend"]
    INF --> QUSDC["QUSDC"]
    INF --> BF["Bondfire"]
    INF --> DS["DevStation"]
```

| Layer | Components |
| --- | --- |
| **Blockchain infrastructure** | QIE Blockchain, the EVM-compatible Layer 1 that QIE owns and operates |
| **Flagship products** | QIE ID (Verify), QIE Wallet (Transact), OctopusWork (Work) |
| **Shared infrastructure** | QIEDEX, QIELend, QUSDC, Bondfire, DevStation |

## Flagship products

| Product | What it does | Link |
| --- | --- | --- |
| **QIE ID** (Verify) | One verified identity: prove who you are, sign in elsewhere with reusable KYC, and protect payments against invoice and bank-detail fraud. "QIE it" means verify it. | [id.qie.digital](https://id.qie.digital) |
| **QIE Wallet** (Transact) | Self-custody wallet for QIE, with an AI assistant and an MCP connector for AI agents. | [qiewallet.me](https://www.qiewallet.me) |
| **OctopusWork** (Work) | AI work, completed and independently checked. | [octopuswork.ai](https://octopuswork.ai) |

## Shared infrastructure on QIE Blockchain

- [QIEDEX](https://www.dex.qie.digital/): on-chain exchange
- [QIELend](https://www.qielend.qie.digital/): lending
- QUSDC: QIE's stablecoin
- [Bondfire](https://bondfire.qie.digital/): launch and bonding platform
- [DevStation](https://devstation.qie.digital/): AI developer platform for building and deploying on QIE

## Build on QIE

- [Developer documentation](https://docs.qie.digital/)
- [QIE Academy](https://academy.qie.digital/)
- [Mainnet explorer](https://mainnet.qie.digital/) · [Testnet explorer](https://testnet.qie.digital/)
- [QIE Wallet MCP connector](https://mcp.qie.digital/)
- [QIE Hackathon](https://hackathon.qie.digital/)

## Official repositories

**Core and node**
- [qieadmin/QIE-Blockchain](https://github.com/qieadmin/QIE-Blockchain): QIE Blockchain source code (Cosmos SDK, CometBFT, EVM)
- [qieadmin/qiev3-mainnet](https://github.com/qieadmin/qiev3-mainnet): official mainnet node binaries and releases (latest: v7), with the [release changelog](https://github.com/qieadmin/qiev3-mainnet/blob/main/CHANGELOG.md)
- [qieadmin/qie](https://github.com/qieadmin/qie): mainnet genesis file

**Identity, wallet and AI agents**
- [qie-blockchain/qie-id-snap](https://github.com/qie-blockchain/qie-id-snap): MetaMask Snap that resolves QIE ID names
- [qieadmin/qie-wallet-mcp-listing](https://github.com/qieadmin/qie-wallet-mcp-listing): public listing pack for the QIE Wallet MCP connector

**SDKs**
- [qieadmin/qie-lend-sdk](https://github.com/qieadmin/qie-lend-sdk): JavaScript SDK for QIELend
- [qieadmin/qusdc-sdk](https://github.com/qieadmin/qusdc-sdk): JavaScript SDK for the QUSDC vault

**Developer platform and brand**
- [qieadmin/dev-shipyard](https://github.com/qieadmin/dev-shipyard): DevStation source
- [qieadmin/qie-logo](https://github.com/qieadmin/qie-logo): official QIE logos and brand kit

**Legacy**
- [qie-blockchain/qi-chain](https://github.com/qie-blockchain/qi-chain): earlier QIE node codebase, kept for reference. For current node software use [QIE-Blockchain](https://github.com/qieadmin/QIE-Blockchain) and the [v7 releases](https://github.com/qieadmin/qiev3-mainnet/releases).

## Hackathon 3.0 winners

Winning projects from QIE Hackathon 3.0. These are independent community projects, built and maintained by their own teams, not by QIE:

| Project | Repository |
| --- | --- |
| Veriga | [angelraph/VERIQA](https://github.com/angelraph/VERIQA) |
| Landfall | [Femtech-web/Landfall](https://github.com/Femtech-web/Landfall) |
| Tapname | [xaorao/tapname](https://github.com/xaorao/tapname) |
| Kawal | [aimanmalib/kawal](https://github.com/aimanmalib/kawal) |
| Todoku | [Blockchain-Oracle/todoku](https://github.com/Blockchain-Oracle/todoku) |
| Qarta Pay | [AbdoViper23/Qarta-Pay](https://github.com/AbdoViper23/Qarta-Pay) |
| Showmark | [Adwaitbytes/showmark](https://github.com/Adwaitbytes/showmark) |
| Verum | [valeriusxix/Verum](https://github.com/valeriusxix/Verum) |

## Built by the community

Other projects built by developers and hackathon teams on QIE (independent projects, not maintained by QIE):

- [OneNov0209/qie-nexus-explorer](https://github.com/OneNov0209/qie-nexus-explorer): community block explorer for QIE Mainnet
- [ulsreall/qie-lens](https://github.com/ulsreall/qie-lens): real-time QIE explorer and analytics dashboard
- [caelum0x/qie-forge](https://github.com/caelum0x/qie-forge): AMM, lending vault, SDK and CLI for QIE
- [martinvibes/truevendor](https://github.com/martinvibes/truevendor): confirmation-of-payee checks for social sellers, built on QIE ID
- [ayushsingh82/QGate](https://github.com/ayushsingh82/QGate): AI agents prove ownership with QIE ID and pay per API call in QUSDC

Built something on QIE? Open an issue on this repository to be listed.

## External ecosystem integrations

QIE network and wallet integrations contributed to third-party open-source projects:

| Project | Contribution | Status |
| --- | --- | --- |
| Cosmos Chain Registry | [cosmos/chain-registry#7641](https://github.com/cosmos/chain-registry/pull/7641): add QIE chain registry entry | Merged |
| Cosmos Chain Registry | [cosmos/chain-registry#7669](https://github.com/cosmos/chain-registry/pull/7669): add QIE <> Osmosis IBC channel | Merged |
| Cosmos Chain Registry | [cosmos/chain-registry#8129](https://github.com/cosmos/chain-registry/pull/8129): add NodeSafe endpoints and explorer for QIE | Merged |
| Ethereum chain list (chainid.network) | [ethereum-lists/chains#8897](https://github.com/ethereum-lists/chains/pull/8897): add eip155-1990 (QIE Mainnet) | Open, under review |
| Ant Design Web3 | [ant-design/ant-design-web3#1624](https://github.com/ant-design/ant-design-web3/pull/1624): add QIE Wallet support | Open, under review |

## Security and audits

- Report a suspected vulnerability privately to **info@qie.digital** or see the security policy of the relevant repository, for example [QIE-Blockchain SECURITY.md](https://github.com/qieadmin/QIE-Blockchain/blob/main/SECURITY.md). Please do not open public issues for security reports.
- Third-party security audit reports will be published here once remediation of their findings has been signed off.

## Links

- [About QIE Blockchain](https://www.qie.digital)
- X: [x.com/qieblockchain](https://x.com/qieblockchain)
- Telegram: [t.me/QIE_blockchain](https://t.me/QIE_blockchain)
- Discord: [discord.com/invite/8DD4kSHBvr](https://discord.com/invite/8DD4kSHBvr)

---

The canonical home of the active public QIE repositories is [github.com/qieadmin](https://github.com/qieadmin).
