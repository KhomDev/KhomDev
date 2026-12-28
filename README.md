<div align="center">

<img src="assets/khomdev-banner.gif" alt="KhomDev: blockchain security engineer, DeFi audits. Solana, NEAR, EVM, Rust." width="1200" />

# KhomDev

**I find bugs in smart contracts before someone else does.**

Yuriy Khomenkov · independent smart contract security researcher  
Open to full-time Blockchain / AI Security Engineering roles and private audits · every finding proven on the real contracts

[khomdev.org](https://khomdev.org) ·
[X @YKhomenkov](https://x.com/YKhomenkov) ·
[HackenProof](https://hackenproof.com/hackers/KhomDev) ·
[CV](https://khomdev.org/cv/)

Shipped Rust security tooling — [realism-gate](https://github.com/KhomDev/realism-gate), [priorart](https://github.com/KhomDev/priorart) and [suspect](https://github.com/KhomDev/suspect) — with the measurements published.  
38 pull requests merged upstream, including [foundry](https://github.com/foundry-rs/foundry/pull/19273), [rustsec](https://github.com/rustsec/rustsec/pull/1789), [solana-sdk](https://github.com/anza-xyz/solana-sdk/pull/1094) and [nearcore](https://github.com/near/nearcore/pull/16906).

<br />

[![HackenProof](https://img.shields.io/badge/HackenProof-20_paid_·_3_High_·_rank_%23193-e23b32?style=for-the-badge&labelColor=0c0b0a)](https://hackenproof.com/hackers/KhomDev)
[![Rejections](https://img.shields.io/badge/Rejection_log-113_logged_·_55.8%25_preventable-f4f0e8?style=for-the-badge&labelColor=0c0b0a)](https://khomdev.org/#dataset)
[![Writing](https://img.shields.io/badge/Writing-90_articles-a39b90?style=for-the-badge&labelColor=0c0b0a)](https://khomdev.org/research/)

</div>

---

## Selected proof

- [Ledgity Yield case study](https://khomdev.org/record/ledgity-migration-boundary/) — public credit for a private yield-accounting disclosure.
- [foundry-rs/foundry#19273](https://github.com/foundry-rs/foundry/pull/19273) — `forge flatten`, `forge lint` and `forge selectors collision` name the path they could not resolve instead of printing a bare OS error.
- [My recall number was wrong twice: measuring what a PoC checker misses](https://paragraph.com/@khomdev/my-recall-number-was-wrong-twice-measuring-what-a-poc) — two withdrawn mutation-recall tables for realism-gate, and the fix measured before it shipped.
- [No Sorry](https://github.com/KhomDev/nosorry) — a free Lean 4 course for smart-contract auditors, where a failed proof is a finding.

## A model may / A model never

**A model may** read code with me, suggest leads, propose a severity, and draft the report.

**A model never** submits anything or ships an unverified claim—I verify every PoC on the real contracts and sign off on every severity and report myself.

---

## Featured work

Audit tools first, then the Solana and Lean learning paths, then the Vyper and NEAR work. All links below are public and verified. MITNC-1.1: free for anyone — individuals, teams, and internal commercial use — just not for scrapers or capture.

| Project | What it is | Links |
| --- | --- | --- |
| **[realism-gate](https://github.com/KhomDev/realism-gate)** | Does the proof prove the claim? A Rust CLI that reads Foundry, Solana and Move PoCs and binds each report claim to `SHOWN`, `NOT SHOWN`, `CONTRADICTED`, or `NOT CHECKABLE`. 20 rules, JSON/SARIF, a GitHub Action and a read-only MCP server. v1.8.1. | [GitHub](https://github.com/KhomDev/realism-gate) · [crates.io](https://crates.io/crates/realism-gate) · [in pashov/ai-web3-security](https://github.com/pashov/ai-web3-security) · [in awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) · [recall write-up](https://paragraph.com/@khomdev/my-recall-number-was-wrong-twice-measuring-what-a-poc) |
| **[priorart](https://github.com/KhomDev/priorart)** | Is it new, in scope, and payable? Local dossiers from the program files you already saved — known issues, prior audits, exclusion clauses, payout tiers. Retrieval only: it never says “duplicate”. v0.2.5. The 113-rejection dataset lives here. | [GitHub](https://github.com/KhomDev/priorart) · [crates.io](https://crates.io/crates/priorart) · [in pashov/ai-web3-security](https://github.com/pashov/ai-web3-security) · [in awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) |
| **[suspect](https://github.com/KhomDev/suspect)** | Which assumption can an attacker break? Lists what checks every account or state item at each entry point of a smart contract, and names two entry points when one enforces a relation that the other skips. Reads Solana (Anchor, Native, Pinocchio), Solidity (Foundry), Vyper, Move (Sui, Aptos) and CosmWasm. Offline, with JSON/SARIF output, an MCP server and an AI skill. A map, never a verdict: no severity, and the experimental bug guesses are off by default because they did not beat a plain checklist. An audit found wrong checks in the map: those are fixed, but 0.4.0 has other [known errors](https://github.com/KhomDev/suspect/blob/main/docs/limitations.md), so there is no accuracy rate until it is re-measured. v0.4.0, in development. | [GitHub](https://github.com/KhomDev/suspect) · [crates.io](https://crates.io/crates/suspect) · [release](https://github.com/KhomDev/suspect/releases/tag/v0.4.0) · [write-up](https://paragraph.com/@khomdev/a-checklist-still-beats-my-solana-bug-hypothesis-generator) |
| **[Rugproof](https://github.com/KhomDev/rugproof)** | From Rust basics to code that can't be rugged. A free Solana security path in five guides: Rust, accounts and PDAs, Anchor internals, auditing and the Agave runtime, then 16 bug classes and real exploits (Wormhole, Cashio, Mango and more) with vulnerable code next to the fix. Tested Rust exercises. | [GitHub](https://github.com/KhomDev/rugproof) |
| **[No Sorry](https://github.com/KhomDev/nosorry)** | A failed proof is a finding. A free Lean 4 course for smart-contract auditors in ten modules: model a contract, state its security properties as theorems, prove them, and turn a stuck proof into an exploit. Seven real incidents (The DAO, Parity, BeautyChain, Hundred, Curve/Vyper, Balancer, Cetus) rebuilt as kernel-checked PoCs with fix theorems. 99 graded exercises; CI compiles every snippet and audits the axioms of 608 theorems. | [GitHub](https://github.com/KhomDev/nosorry) · [write-up](https://paragraph.com/@khomdev/no-sorry-lean-4-for-smart-contract-auditors) |
| **[vyper-scales](https://github.com/KhomDev/vyper-scales)** | Open evidence tooling for Vyper: cross-contract seam coverage (`seamcheck`), compiler semantic diffs, and a signature compatibility matrix. Unparsed `extcall` / `raw_call` is `UNASSESSED`, not a silent skip. | [GitHub](https://github.com/KhomDev/vyper-scales) |
| **[TriagePay](https://github.com/KhomDev/TriagePay)** | A policy wallet on NEAR for AI agents that pay per call (x402). The agent signs; the contract decides. Prompt-injected payees are refused on chain. | [GitHub](https://github.com/KhomDev/TriagePay) · [demo](https://triagepay-demo.vercel.app) |
| **[Vibe Wallet](https://github.com/KhomDev/vibe-wallet)** | Talk to your NEAR wallet. Voice or text becomes a proposed transaction, limits in code check it, and nothing is signed until you confirm. Live on mainnet. | [GitHub](https://github.com/KhomDev/vibe-wallet) · [app](https://vibe-wallet-flame.vercel.app) |

```text
cargo install priorart --locked && priorart check finding.md
cargo install realism-gate --locked && realism-gate check test/ --report finding.md
```

Also public: the four Flywheel Vyper protocols on GitLab — [tare](https://gitlab.com/khomdev-group/tare), [keep](https://gitlab.com/khomdev-group/keep), [coil](https://gitlab.com/khomdev-group/coil), [veforge](https://gitlab.com/khomdev-group/veforge) — and [vyper-upgrade-receipt](https://github.com/KhomDev/vyper-upgrade-receipt).

---

## Merged upstream

38 pull requests merged into production tooling and protocols, code and docs. Full list with one line each on the [CV](https://khomdev.org/cv/).

**foundry-rs/foundry** [#18697](https://github.com/foundry-rs/foundry/pull/18697), [#19273](https://github.com/foundry-rs/foundry/pull/19273), [#19444](https://github.com/foundry-rs/foundry/pull/19444) · **foundry-rs/starknet-foundry** [#4729](https://github.com/foundry-rs/starknet-foundry/pull/4729) · **rustsec/rustsec** [#1789](https://github.com/rustsec/rustsec/pull/1789), [#1794](https://github.com/rustsec/rustsec/pull/1794), [#1808](https://github.com/rustsec/rustsec/pull/1808), [#1810](https://github.com/rustsec/rustsec/pull/1810) · **anza-xyz/solana-sdk** [#1094](https://github.com/anza-xyz/solana-sdk/pull/1094) · **anza-xyz/cargo-build-sbf** [#124](https://github.com/anza-xyz/cargo-build-sbf/pull/124), [#126](https://github.com/anza-xyz/cargo-build-sbf/pull/126), [#128](https://github.com/anza-xyz/cargo-build-sbf/pull/128) · **anza-xyz/wincode** [#528](https://github.com/anza-xyz/wincode/pull/528) · **LiteSVM/litesvm** [#468](https://github.com/LiteSVM/litesvm/pull/468) · **solana-foundation/surfpool** [#980](https://github.com/solana-foundation/surfpool/pull/980), [#981](https://github.com/solana-foundation/surfpool/pull/981) · **solana-foundation/kora** [#791](https://github.com/solana-foundation/kora/pull/791), [#803](https://github.com/solana-foundation/kora/pull/803), [#842](https://github.com/solana-foundation/kora/pull/842), [#856](https://github.com/solana-foundation/kora/pull/856) · **codama-idl/codama** [#1292](https://github.com/codama-idl/codama/pull/1292) · **near/nearcore** [#16906](https://github.com/near/nearcore/pull/16906), [#16943](https://github.com/near/nearcore/pull/16943), [#16962](https://github.com/near/nearcore/pull/16962) · **near/near-cli-rs** [#726](https://github.com/near/near-cli-rs/pull/726), [#731](https://github.com/near/near-cli-rs/pull/731), [#741](https://github.com/near/near-cli-rs/pull/741), [#766](https://github.com/near/near-cli-rs/pull/766) · **near/near-sdk-rs** [#1695](https://github.com/near/near-sdk-rs/pull/1695) · **near/mpc** [#5227](https://github.com/near/mpc/pull/5227), [#5243](https://github.com/near/mpc/pull/5243) · **near/near-token-rs** [#30](https://github.com/near/near-token-rs/pull/30) · **out-layer/outlayer** [#43](https://github.com/out-layer/outlayer/pull/43) · **x402-foundation/x402** [#4327](https://github.com/x402-foundation/x402/pull/4327), [#4342](https://github.com/x402-foundation/x402/pull/4342), [#4431](https://github.com/x402-foundation/x402/pull/4431), [#4481](https://github.com/x402-foundation/x402/pull/4481) · **modelcontextprotocol/rust-sdk** [#1758](https://github.com/modelcontextprotocol/rust-sdk/pull/1758)

---

## Latest research

- **[95% on the claims I fixed, 87% on the ones I hadn’t seen](https://paragraph.com/@khomdev/suspect-map-accuracy-round-8)** (26 Dec 2026). Round 8 of suspect. Every known error in its Solana account map was fixed; on a new 60-claim sample it went from 51 right to 52, below the 90% bar set in advance. Why the 95% is a training score, and the surviving mutants CI found that the local run missed.
- **[I finally checked my Solana map against the source. 36 of 62 claims were right.](https://paragraph.com/@khomdev/suspect-map-accuracy-round-7)** (26 Dec 2026). Round 7 of suspect. The first audit of the map against the Rust source of seven public programs, by AI readers: what was wrong, the fixes, and the fresh sample (34 of 40) that missed the bar.
- **[No Sorry: a free Lean 4 course for smart-contract auditors, where a failed proof is a finding](https://paragraph.com/@khomdev/no-sorry-lean-4-for-smart-contract-auditors)** (20 Dec 2026). What the course covers, how CI keeps the prose matched to compiled Lean, why `bv_decide` is not kernel-only when it calls its SAT solver, and what proofs about hand-written models do not tell you about deployed bytecode.
- **[A checklist still beats my Solana bug-hypothesis generator. Here is what I’m shipping instead.](https://paragraph.com/@khomdev/a-checklist-still-beats-my-solana-bug-hypothesis-generator)** (10 Dec 2026). Six measured rounds of suspect against a plain checklist: 0/17 against 3/17 on production bugs, and 10 of 320 planted protection removals noticed. Why generators that fire on deviation from a program's own code hit a ceiling, and why suspect 0.1.0 ships the account-constraint map instead.
- **[My recall number was wrong twice: measuring what a PoC checker misses](https://paragraph.com/@khomdev/my-recall-number-was-wrong-twice-measuring-what-a-poc)** (10 Dec 2026). Two withdrawn mutation-recall tables for realism-gate, a setup gate that hid 27 of 72 mutants, a fix measured on both axes before it shipped in 1.6.0, and a `--fail-on` gate that could not fail a build.

All 90 articles, 36 on Paragraph and 54 more on X: [khomdev.org/research](https://khomdev.org/research/).

---

## Record

The numbers on [khomdev.org](https://khomdev.org), 20 Dec 2026:

- **20 paid findings** across 54 programs — **3 High**, 17 Low — every one accepted by the team that owned the code
- **HackenProof** leaderboard **#193**, 669 reputation
- **113 rejected reports**, logged in the open — **55.8%** could have been stopped from the public record
- Public credit from [Ledgity Yield](https://khomdev.org/record/ledgity-migration-boundary/) for a private yield-accounting disclosure

I pin scope to a commit, try to break the invariants the protocol depends on, and report only what I've proven with a test against the real contracts.

---

## Merged into AI audit tooling

15 pull requests merged into [pashov/skills](https://github.com/pashov/skills), the Pashov Audit Group collection of AI audit skills. One line each on the [CV](https://khomdev.org/cv/).

**pashov/skills** [#56](https://github.com/pashov/skills/pull/56), [#57](https://github.com/pashov/skills/pull/57), [#58](https://github.com/pashov/skills/pull/58), [#59](https://github.com/pashov/skills/pull/59), [#60](https://github.com/pashov/skills/pull/60), [#65](https://github.com/pashov/skills/pull/65), [#66](https://github.com/pashov/skills/pull/66), [#67](https://github.com/pashov/skills/pull/67), [#68](https://github.com/pashov/skills/pull/68), [#69](https://github.com/pashov/skills/pull/69), [#70](https://github.com/pashov/skills/pull/70), [#71](https://github.com/pashov/skills/pull/71), [#81](https://github.com/pashov/skills/pull/81), [#82](https://github.com/pashov/skills/pull/82), [#83](https://github.com/pashov/skills/pull/83)

---

## Open-source AI

**[no-gpu-no-gatekeepers](https://github.com/KhomDev/no-gpu-no-gatekeepers)** — CPU-only, zero-slop contributor workflow and installable agent skill covering 23 core open-weights AI repositories (`llama.cpp`, `vllm`, `ollama`, `sglang`, `unsloth`, `open-webui`, `transformers`, `OpenHands`, `hermes-agent`, `atomic-agents`, `llguidance`, `auto-round`, `llm-compressor`, `xgrammar`, `openvino.genai`, `text-embeddings-inference`, `onnxruntime-genai`, `lm-evaluation-harness`, `opencompass`, `ktransformers`, `mteb`, `docling`, `atomic-agent`). [Repo](https://github.com/KhomDev/no-gpu-no-gatekeepers) · [Write-up](https://paragraph.com/@khomdev/no-gpu-no-gatekeepers)

Merged pull requests from this workflow:

| PR | Fix | Merged |
| --- | --- | --- |
| **[ggml-org/llama.cpp#35499](https://github.com/ggml-org/llama.cpp/pull/35499)** | Fix Hugging Face dataset URL regex and 404 `repo_url` generation in `gguf-py/gguf/metadata.py`. | 2026-12-22 |
| **[embeddings-benchmark/mteb#6562](https://github.com/embeddings-benchmark/mteb/pull/6562)** | Correct the `category` of 18 audio and image classification and clustering tasks, so filtering by category finds them. | 2026-12-25 |
| **[embeddings-benchmark/mteb#6561](https://github.com/embeddings-benchmark/mteb/pull/6561)** | Correct the reference links of 26 tasks that opened an unrelated paper or page. | 2026-12-25 |
| **[docling-project/docling#6264](https://github.com/docling-project/docling/pull/6264)** | Convert italic Greek letters in Word and PowerPoint equations to LaTeX, so `𝛿` becomes `\delta`. | 2026-12-26 |
| **[Eigenwise/atomic-agents#553](https://github.com/Eigenwise/atomic-agents/pull/553)** | Delete the temporary clone on Windows after the `atomic` CLI closes. | 2026-12-26 |
| **[embeddings-benchmark/mteb#6586](https://github.com/embeddings-benchmark/mteb/pull/6586)** | Correct the `category` of 23 text classification and clustering tasks, so filtering by category finds them. | 2026-12-26 |
| **[embeddings-benchmark/mteb#6607](https://github.com/embeddings-benchmark/mteb/pull/6607)** | Correct the release year of seven embedding models, based on their Hugging Face repositories. | 2026-12-26 |
| **[embeddings-benchmark/mteb#6606](https://github.com/embeddings-benchmark/mteb/pull/6606)** | Correct the embedding size or memory use listed for seven models. | 2026-12-26 |
| **[unslothai/unsloth#25311](https://github.com/unslothai/unsloth/pull/25311)** | Read LaTeX fractions without braces in the GRPO math reward, so `\frac12` counts as 0.5 instead of 12. | 2026-12-26 |
| **[unslothai/unsloth#25312](https://github.com/unslothai/unsloth/pull/25312)** | Read mixed numbers in the GRPO math reward, so `3 1/2` counts as 3.5 instead of 0.5. | 2026-12-26 |
| **[unslothai/unsloth#25449](https://github.com/unslothai/unsloth/pull/25449)** | Hide the whole login in a provider URL in the logs when the password contains `@`. | 2026-12-26 |
| **[embeddings-benchmark/mteb#6610](https://github.com/embeddings-benchmark/mteb/pull/6610)** | Correct the descriptions of nine tasks, most of them copied from another dataset. | 2026-12-27 |
| **[embeddings-benchmark/mteb#6613](https://github.com/embeddings-benchmark/mteb/pull/6613)** | Correct the license of 40 tasks whose datasets do not allow commercial use. | 2026-12-27 |
| **[embeddings-benchmark/mteb#6609](https://github.com/embeddings-benchmark/mteb/pull/6609)** | Correct the citations of 11 tasks that cited an unrelated paper. | 2026-12-27 |

---

## Stack

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=f4f0e8" />
  <img alt="Python" src="https://img.shields.io/badge/Python-0c0b0a?style=for-the-badge&logo=python&logoColor=f4f0e8" />
  <img alt="Solidity" src="https://img.shields.io/badge/Solidity-0c0b0a?style=for-the-badge&logo=solidity&logoColor=f4f0e8" />
  <img alt="Vyper" src="https://img.shields.io/badge/Vyper-0c0b0a?style=for-the-badge&logo=ethereum&logoColor=ff6a5c" />
  <img alt="Move" src="https://img.shields.io/badge/Move-0c0b0a?style=for-the-badge&logoColor=f4f0e8" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0c0b0a?style=for-the-badge&logo=typescript&logoColor=f4f0e8" />
  <br />
  <img alt="Foundry" src="https://img.shields.io/badge/Foundry-0c0b0a?style=for-the-badge&logo=foundry&logoColor=e23b32" />
  <img alt="Echidna" src="https://img.shields.io/badge/Echidna-0c0b0a?style=for-the-badge" />
  <img alt="Solana" src="https://img.shields.io/badge/Solana-0c0b0a?style=for-the-badge&logo=solana&logoColor=f4f0e8" />
  <img alt="NEAR" src="https://img.shields.io/badge/NEAR-0c0b0a?style=for-the-badge&logo=near&logoColor=00EC97" />
  <img alt="EVM" src="https://img.shields.io/badge/EVM-0c0b0a?style=for-the-badge&logo=ethereum&logoColor=f4f0e8" />
</p>

---

## Elsewhere

- Site — [khomdev.org](https://khomdev.org)
- Writing — [khomdev.org/research](https://khomdev.org/research/) · [Paragraph](https://paragraph.com/@khomdev)
- X — [@YKhomenkov](https://x.com/YKhomenkov)
- Email — [yuriykhomenkov@gmail.com](mailto:yuriykhomenkov@gmail.com)

If you are a researcher: the data is free, and the tools run locally with no account.  
If you are a team: I am available for scoped review, and I will tell you what I could not break.
