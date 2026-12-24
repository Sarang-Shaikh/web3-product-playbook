# :chains: Web3 Product Playbook

[![Docs check](https://github.com/Sarang-Shaikh/web3-product-playbook/actions/workflows/docs-check.yml/badge.svg)](https://github.com/Sarang-Shaikh/web3-product-playbook/actions/workflows/docs-check.yml)
![Chapters](https://img.shields.io/badge/chapters-6-0F766E?style=flat-square)
![Audience](https://img.shields.io/badge/for-product%20managers%20and%20BAs-2563EB?style=flat-square)
![Not advice](https://img.shields.io/badge/not-investment%20or%20legal%20advice-475569?style=flat-square)

A product and business analysis playbook for blockchain and crypto products. It is about deciding whether to use a chain, and then specifying the product so it is usable, safe and lawful. It is not about trading, prices or which token to buy.

## Chapters

| # | Chapter | Answers | Contains |
|---|---|---|---|
| 1 | :question: [When to use a blockchain](01-when-to-use-a-blockchain.md) | Does this product need a chain at all? | 5-question test, 7 product types, 5 worked decisions, the hybrid default |
| 2 | :purse: [Wallets and onboarding](02-wallets-and-onboarding.md) | How do normal people get in? | 4 custody models, onboarding funnel, 6 friction fixes, 7 wallet requirements |
| 3 | :coin: [Token design](03-token-design.md) | What should the token do? | 4 token types, purpose test, design sheet, sources and sinks, 6 regulatory red flags |
| 4 | :page_with_curl: [Smart contract requirements](04-smart-contract-requirements.md) | How do you specify code that cannot be patched? | Roles, 7 functions, 7 invariants, 7 failure classes, assurance plan |
| 5 | :shield: [Risk and compliance](05-risk-and-compliance.md) | What can go wrong and who will ask? | 10-risk register, 10 compliance questions, privacy on an immutable ledger, first-hour runbook |
| 6 | :coffee: [Case: BeanPass](06-case-beanpass.md) | What does this look like on a real small product? | A shared loyalty network across 5 cafes, run through the playbook |

New to the terms? The [glossary](glossary.md) defines 60 of them in plain English, each linked to the chapter where it is used.

## 7 positions this playbook takes

1. **Most products do not need a chain.** Run the test first.
2. **Put on-chain only what must be shared, neutral and permanent.** Everything else stays off-chain.
3. **Hide the crypto.** Users should experience the product, not the wallet.
4. **Start with the lowest regulatory bar.** Non-transferable, earned through use, no cash-out.
5. **Specify invariants, not only functions.** What must always be true is what gets tested.
6. **No personal data on-chain.** What is written cannot be withdrawn.
7. **No single key.** Operator rights sit in a multi-signature account.

## Who it is for

| Reader | Use it to |
|---|---|
| Product manager new to Web3 | Decide whether a chain earns its place in the product |
| Business analyst | Write a contract specification a developer and an auditor can both work from |
| Founder | See the regulatory and security questions before spending on a build |
| Engineer | Find out what product and compliance will ask for |

## Scope and limits

This is a product playbook. It contains no price views, no trading guidance and no recommendation to buy, sell or hold anything. Regulation of digital assets differs by country and changes often, so the compliance chapter lists questions for a specialist. Figures are worked examples.

## Related

- [loyalty-rewards-playbook](https://github.com/Sarang-Shaikh/loyalty-rewards-playbook): programme design, points economics and ledger design
- [cybersecurity-playbook](https://github.com/Sarang-Shaikh/cybersecurity-playbook): security requirements, threat modelling and incident response
- [ba-systems-toolkit](https://github.com/Sarang-Shaikh/ba-systems-toolkit): requirements, evals and UAT templates

## Author

[Sarang Shaikh](https://github.com/Sarang-Shaikh), AI/ML Product Lead and Technical Business and Systems Analyst, Sydney. [LinkedIn](https://www.linkedin.com/in/sarangshaikh/)
