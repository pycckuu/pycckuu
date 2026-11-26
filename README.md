# Igor Markelov, Ph.D.

**Hands-on Systems Architect · Blockchain Infrastructure, Rust, Applied Cryptography & AI Systems**

[LinkedIn](https://www.linkedin.com/in/igor-markelov/) · [X (@0xd00b)](https://x.com/0xd00b) · [Igra Labs](https://igralabs.com)

10+ years building production software across blockchain execution, zero-knowledge systems, and machine learning. Hands-on architect and primary implementer of most of Igra's custom non-contract stack (Rust/Reth execution, block building, and node operations); previously architected Panther Protocol's full privacy dApp and led engineering and data science teams.

## Core Stack

| Domain | Technologies |
| --- | --- |
| **Systems & Execution** | Rust, Tokio, Reth, EVM, Rollups, JSON-RPC, gRPC (`tonic`) |
| **Cryptography & Web3** | Zero-Knowledge Proofs, Circom, RISC Zero, Solidity, Hardhat |
| **AI & ML** | Multi-Model Agent Workflows, Neural Networks, Reinforcement Learning, Python, PyTorch, TensorFlow, Scikit-Learn |
| **Backend & Operations** | TypeScript, Node.js, Docker, AWS, PostgreSQL, 24/7 Production On-Call |

## Experience

### Head of Engineering, [Igra Labs](https://igralabs.com) *(02.2025 to present · Remote)*
- Architect and primary hands-on implementer of most of the custom non-contract stack for an EVM-compatible rollup on Kaspa BlockDAG.
- Built the block builder, orchestration ([igra-orchestra](https://github.com/IgraLabs/igra-orchestra)), E2E validation, node-health, RPC load-balancing, and execution-wrapper components; implemented production wallet and RPC functionality ([igra-rpc-provider](https://github.com/IgraLabs/igra-rpc-provider), [kaswallet](https://github.com/IgraLabs/kaswallet)).
- Customized Reth-based execution for Igra, with merged upstream fixes for [canonical state unwind (#17938)](https://github.com/paradigmxyz/reth/pull/17938) and [payload-attribute processing (#16676)](https://github.com/paradigmxyz/reth/pull/16676). Cover 24/7 production on-call.

### Postdoctoral Research Intern, [Nethermind](https://www.nethermind.io/) *(02.2025 to 05.2025 · Remote)*
- Implemented Rust components for the LaBRADOR / Falcon research effort for Ethereum: [Ajtai commitments (#21)](https://github.com/NethermindEth/condor-rs/pull/21) and [hierarchical lattice commitments (#40)](https://github.com/NethermindEth/condor-rs/pull/40), with tests and protocol documentation ([condor-rs](https://github.com/NethermindEth/condor-rs), [folded-falcon](https://github.com/NethermindEth/folded-falcon)).

### Architect / Tech Lead, [Panther Protocol](https://github.com/pantherfoundation) *(10.2021 to 02.2025 · Remote)*
- Architected the full privacy dApp, personally implemented core components and selected Solidity contracts (including `PrpVoucherGrantor` in [panther-core](https://github.com/pantherfoundation/panther-core)), and led team delivery across client, proving, and contract integration.
- Built [Oshiya's ZK miner and core SDK](https://github.com/pantherfoundation/oshiya) and [DataEscrow](https://github.com/pantherfoundation/escrow) end to end (ECC decryption, HMAC integrity, CLI/Docker); implemented browser proof/signing, encryption, and wallet/UTXO synchronization.
- Prepared and ran Panther's trusted setup ceremony, and collaborated from the engineering side with external audit teams including Veridise.

### Head of Data Science & Machine Learning Engineer, Farmy.ch *(05.2018 to 10.2021 · Switzerland)*
- **Head of Data Science (09.2020 to 10.2021):** Architected the end-to-end ML pipeline (data acquisition, model training, deployment, monitoring, measurement, and retraining) and built and mentored the data science team.
- **Machine Learning Engineer (05.2018 to 09.2020):** Built production neural network (NN) and reinforcement learning (RL) models predicting user flows with Scikit-Learn, TensorFlow, PyTorch, and Google Cloud.

<details>
<summary><strong>Earlier Software, Nuclear Engineering & Research Experience (2007 to 2015)</strong></summary>

- **Software Developer, Printchomp** *(05.2013 to 09.2015 · Waterloo, Canada)*: Built scalable web systems with Ruby on Rails, RSpec, JavaScript, and PostgreSQL, plus data analysis on relational databases.
- **Scientific Researcher** *(03.2013 to 09.2015)*: Mathematical modelling, reactive transport, and spectral/Fourier analysis at **Institute of Earth Science (ISTerre)** (France), **Norwegian Institute for Water Research** (Norway), and **Ecohydrology Research Group** (Canada).
- **Engineer, Reactor Systems, JSC Atomenergoproekt** *(03.2007 to 05.2011 · Russia)*: Designed reactor emergency core cooling and containment systems for nuclear power plants.

</details>

## AI Engineering & Open Source

- **Multi-Model Engineering Workflows:** Built an automated two-model development loop (independent planning, cross-critique, single implementer, fresh-session cross-review across security, correctness, complexity, and test quality, plus adversarial audits requiring a code trace or reproduction).
- **Autonomous Agent Infrastructure:** Architected a persistent agent platform with a SQLite task ledger (leases, fencing tokens, idempotent completion), versioned compare-and-set memory, scheduled jobs, email/messaging routing, real-time voice calls, and post-restart delivery receipt reconciliation.
- **Open Source Contributions:** External contributions landed on [hamedgitty/bloks](https://github.com/hamedgitty/bloks) ([#115](https://github.com/hamedgitty/bloks/pull/115) agent delivery, [#532](https://github.com/hamedgitty/bloks/pull/532) turn timeout and process cleanup, [#550](https://github.com/hamedgitty/bloks/pull/550) shared ACP driver migration), [openclaw/openclaw#9823](https://github.com/openclaw/openclaw/pull/9823) (cron scheduler fix), and [protofire/solhint#351](https://github.com/protofire/solhint/pull/351).
- **ProofFrame:** Solo-authored [pycckuu/proof-frame](https://github.com/pycckuu/proof-frame) (MIT), a RISC Zero ZK content-authenticity prototype proving real camera signatures and allowed edits without exposing photographer metadata (ENS, World ID, IPFS, relayer).

## Recognition & Talk

| Year | Event / Award | Details |
| --- | --- | --- |
| 2026 | **8th / 67 teams**, [Wonderland CTF Cannes](https://ctf.wonderland.xyz/leaderboard) | Smart-contract and DeFi security CTF (team `de_dust`) |
| 2024 | **Speaker**, [ZK Hub at Devcon 7](https://www.youtube.com/watch?v=iVnbZvMr5bA) | *Private Data Sharing to Enable Compliant DeFi* |
| 2024 | **Coinbase CDP Award**, [ETHGlobal Bangkok](https://ethglobal.com/showcase/zeeca-vns18) | ZEECA autonomous zkTLS agents |
| 2022 | **ZKSync Award**, [ETHLisbon](https://twitter.com/zksync/status/1591076827547590657) | Privacy and ZK hackathon award |
| 2019, 2021 | **Swiss E-commerce Award** | [Twice Best Marketplace](https://digital-commerce-award.ch/award-2021/nominierungen-2021/) (Farmy.ch) |
| 2019 | **Main Prize**, ETHWaterloo & [CryptoLife](https://hackathon.status.im) | [Wallet Notify](https://devpost.com/software/wallet-notify) (one of five overall winning teams) |

## Education & Languages

- **Ph.D., Computational Modelling**, University of Waterloo, Canada *(2014 to 2018)*
- **M.Eng., Nuclear Engineering** *(2005 to 2007)* & **B.Eng., Technical Physics** *(2001 to 2005)*, Moscow Power Engineering Institute, Russia
- **0xMacro**, [Smart Contract Engineering Fellowship](https://0xmacro.com/fellowship) *(2022, educational fellowship)*
- **Languages:** Russian (Native) · English (C1) · Spanish (B2) · Ukrainian (A2) · Catalan (A1)
