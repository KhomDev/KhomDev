<div align="center">

<img src="assets/khomdev-banner.gif" alt="KhomDev: blockchain security engineer, DeFi audits. Solana, NEAR, EVM, Rust." width="1200" />

# Yuriy Khomenkov

**I audit DeFi contracts and build tools that check whether an exploit proof proves its claim.**

Looking for a full-time security engineering role: audit tooling, smart contract audits or AI agent security.  
Remote · Central European Time (UTC+1)

[CV](https://khomdev.org/cv/) ·
[khomdev.org](https://khomdev.org) ·
[HackenProof](https://hackenproof.com/hackers/KhomDev) ·
[X](https://x.com/YKhomenkov) ·
[yuriykhomenkov@gmail.com](mailto:yuriykhomenkov@gmail.com)

</div>

## Start with these three

**[Ledgity Yield: a credited finding](https://khomdev.org/record/ledgity-migration-boundary/)**  
A migration path skipped a fee, so entering one second before midnight earned a full day of yield. I reported it privately with a Foundry test. Ledgity made its legacy tokens withdrawal-only and [credited me in its AUDIT.md](https://github.com/LedgityLabs/ledgity-v2-contracts/blob/a48e6cb666092eaef0693277451986a7e426573a/AUDIT.md#disclosure-history-and-acknowledgements). The money at risk was small, about $3 a day, and the case study says why.

**[realism-gate: does the proof prove the claim?](https://github.com/KhomDev/realism-gate)**  
A Rust CLI that reads Foundry, Solana and Move exploit tests and flags steps a real attacker couldn't take, such as writing the owner's storage slot. It also checks a written report against its test, claim by claim. I publish its error rates, including the bad ones: on 99 public Solana proofs, 46 of 106 flags from its older rules were right.

**[TriagePay: limiting what a hijacked AI agent can spend](https://github.com/KhomDev/TriagePay)**  
A NEAR smart contract wallet that checks every payment an agent asks for. On mainnet, a model told to obey injected instructions sent five payments to the attacker, and the contract refused all five. Hackathon project, finished in December 2026, unaudited. [Testnet demo](https://triagepay-demo.vercel.app).

## Audit record

- **20 paid reports on HackenProof** since I joined in May 2026: 3 High and 17 Low.
- **TCG-VAULT audit contest:** [joint 2nd of 104](https://hackenproof.com/audit-programs/tcg-vault-sc-dualdefense-audit?tab=hackers) by number of paid reports.
- **113 rejected reports,** [logged in public](https://github.com/KhomDev/priorart/tree/main/data/rejections) with the earliest check that would have caught each one. I could have stopped 55.8% of them from the public record.

## Selected upstream work

| Pull request | What it fixed |
| --- | --- |
| [pashov/skills #66](https://github.com/pashov/skills/pull/66) | Any website open in the same browser could overwrite an audit tool's saved selection. |
| [rustsec #1794](https://github.com/rustsec/rustsec/pull/1794) | `cargo-audit` ignored your home settings when a project had its own config file. |
| [x402 #4431](https://github.com/x402-foundation/x402/pull/4431) | The Python SDK couldn't find a payment scheme that was registered by wildcard. |
| [wincode #528](https://github.com/anza-xyz/wincode/pull/528) | Added `Box<str>`, `Rc<str>` and `Arc<str>` support to a Solana serialization library. |
| [foundry #19273](https://github.com/foundry-rs/foundry/pull/19273) | Three `forge` commands reported a missing file without naming it. |

[All my merged pull requests](https://github.com/search?q=author%3AKhomDev+is%3Apr+is%3Amerged+-user%3AKhomDev&type=pullrequests)

## How I use AI

**A model may** read code with me, suggest leads, propose a severity and draft the report.

**A model never** submits anything. I verify every proof on the real contracts and sign off on every severity and report.

Most of my merged upstream pull requests were written with AI assistance, and those pull requests say so. I review each one and answer for it.

## Other work

- **Six Vyper protocols:** [TARE](https://gitlab.com/khomdev-group/tare) (stablecoin), [Keep](https://gitlab.com/khomdev-group/keep) (ERC-4626 vault), [Coil](https://gitlab.com/khomdev-group/coil) (batch-auction exchange) and [veForge](https://gitlab.com/khomdev-group/veforge) (governance) are designed to work as one system on the Sepolia testnet. [LEVY](https://codeberg.org/KhomDev/KhomDev-Levy) makes bad lending debt tradable, and [Tribute](https://codeberg.org/KhomDev/KhomDev-Tribute) handles on-chain subscriptions. About 11,000 lines of contracts and 1,000 tests. Unaudited.
- **[No Sorry](https://github.com/KhomDev/nosorry):** a free Lean 4 course for smart contract auditors, with 99 graded exercises and seven real incidents rebuilt as checked proofs.
- **[Rugproof](https://github.com/KhomDev/rugproof):** a free Solana security path, from Rust basics to real exploits.
- **[priorart](https://github.com/KhomDev/priorart):** checks a finding against known issues, past audits and program rules before you write the proof.
- **[suspect](https://github.com/KhomDev/suspect):** maps what checks each account at each contract entry point. In development. Its bug guesses lost to a plain checklist, so they are off by default.
- **[vyper-scales](https://github.com/KhomDev/vyper-scales)** and **[vyper-upgrade-receipt](https://github.com/KhomDev/vyper-upgrade-receipt):** Vyper security tools. The second shows what changes in a contract when you upgrade the compiler, as a report you can check in CI. Alpha.
- **[Articles](https://khomdev.org/research/):** what I measured, including what didn't work.

The tools are source-available under MITNC-1.1. They are free to use, including at work, except by some AI companies that the [licence](https://github.com/KhomDev/realism-gate/blob/main/LICENSE) defines.
