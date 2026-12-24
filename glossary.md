# Glossary

60 terms used in this playbook, in plain English. Each links to the chapter where it is used. Definitions are short working summaries for product teams, not legal or technical standards.

| Term | Meaning | Read more |
|---|---|---|
| Access control | Rules that set which role may call which contract function | [Chapter 4](04-smart-contract-requirements.md) |
| Allow-list | A list of approved addresses or contracts. Anything not on it is refused | [Chapter 5](05-risk-and-compliance.md) |
| Attestation | A signed statement by a party that something is true | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Audit | A review of contract code by an independent specialist before launch | [Chapter 4](04-smart-contract-requirements.md) |
| Blockchain | A shared record that several parties write to and no single party controls. Also called a chain | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Bridge | A service that moves assets or messages from one chain to another | [Chapter 5](05-risk-and-compliance.md) |
| Burn | To remove tokens from supply for good, for example when a reward is redeemed | [Chapter 3](03-token-design.md) |
| Composability | The ability of contracts and wallets to work with each other without a custom integration | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Custodial wallet | A wallet where the provider holds the keys for the user | [Chapter 2](02-wallets-and-onboarding.md) |
| Custody | Who holds the keys, and so who controls the assets | [Chapter 2](02-wallets-and-onboarding.md) |
| Decentralised finance | Lending, swapping and staking run by smart contracts, not by a bank or broker | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Embedded wallet | A wallet created inside an app through email or social login, with no seed phrase shown | [Chapter 2](02-wallets-and-onboarding.md) |
| Emergency stop | A function that pauses parts of a contract during an incident. Also called pause | [Chapter 4](04-smart-contract-requirements.md) |
| Erasure by unlinking | Deleting the off-chain mapping so on-chain records no longer identify a person | [Chapter 5](05-risk-and-compliance.md) |
| Event | A log entry a contract emits when its state changes, so off-chain systems can index it | [Chapter 4](04-smart-contract-requirements.md) |
| Finality | The point at which a write to the chain can no longer be reversed. Chapter 1 calls these irreversible writes | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Fungible token | A token where every unit is identical, such as points or credits | [Chapter 3](03-token-design.md) |
| Hash | A fixed-length fingerprint of a piece of data. It can be checked against the data but does not reveal it | [Chapter 5](05-risk-and-compliance.md) |
| Invariant | A statement about a contract that must always be true, such as total supply = minted minus burned minus expired | [Chapter 4](04-smart-contract-requirements.md) |
| Issuer | An account that is allowed to mint tokens | [Chapter 4](04-smart-contract-requirements.md) |
| Key | The secret that proves control of an account. Whoever holds it can sign for that account | [Chapter 2](02-wallets-and-onboarding.md) |
| Layer 1 | A base chain that records and secures its own transactions | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Layer 2 | A network built on a layer 1 that offers lower fees and inherits base-layer security | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Linkability | The risk that a wallet address tied to 1 action can be tied to every other action by that address | [Chapter 5](05-risk-and-compliance.md) |
| Mint | To create new tokens | [Chapter 3](03-token-design.md) |
| Multi-signature | An account that acts only when several keys approve, so no single person can act alone | [Chapter 5](05-risk-and-compliance.md) |
| Netting | Offsetting what parties owe each other so that only the difference is paid | [Chapter 6](06-case-beanpass.md) |
| Non-fungible token | A token that is unique, such as a ticket or a membership. Often shortened to NFT | [Chapter 3](03-token-design.md) |
| Non-transferable token | A token bound to 1 account that cannot be sold or moved | [Chapter 3](03-token-design.md) |
| Off-chain | Held in a conventional system, such as your own database, and not written to the chain | [Chapter 1](01-when-to-use-a-blockchain.md) |
| On-chain | Written to the chain, and so shared, public and permanent by default | [Chapter 1](01-when-to-use-a-blockchain.md) |
| On-ramp and off-ramp | Services that exchange ordinary money for crypto assets, and back again | [Chapter 5](05-risk-and-compliance.md) |
| Oracle | A service that supplies outside data to a contract | [Chapter 4](04-smart-contract-requirements.md) |
| Passkey | A sign-in credential held on the user's device that resists phishing. It replaces a password | [Chapter 2](02-wallets-and-onboarding.md) |
| Permissioned chain | A chain where only known, approved parties validate and data can be kept private | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Phishing | Tricking a user into giving up their keys or approving a harmful transaction | [Chapter 2](02-wallets-and-onboarding.md) |
| Property test | A test that runs many random sequences of calls and checks that every invariant still holds | [Chapter 4](04-smart-contract-requirements.md) |
| Reentrancy | A flaw where a call out of a contract lets an attacker call back in before the first update finishes | [Chapter 4](04-smart-contract-requirements.md) |
| Replay | Using the same proof or reference twice to get a result twice | [Chapter 4](04-smart-contract-requirements.md) |
| Revert | A call that fails and undoes all of its changes, as if it never ran | [Chapter 4](04-smart-contract-requirements.md) |
| Seed phrase | A list of 12 or 24 words that restores a self-custody wallet. Lose the phrase, lose the assets | [Chapter 2](02-wallets-and-onboarding.md) |
| Self-custody | The user holds their own keys, with full control and full responsibility | [Chapter 2](02-wallets-and-onboarding.md) |
| Semi-fungible token | Many token kinds in 1 contract, where units of the same kind are identical | [Chapter 3](03-token-design.md) |
| Settlement | Working out and paying what parties owe each other, such as cafes in a shared loyalty network | [Chapter 6](06-case-beanpass.md) |
| Signing | Using a key to approve a transaction or message | [Chapter 2](02-wallets-and-onboarding.md) |
| Sink | Anything that removes tokens from circulation, such as redemption or expiry | [Chapter 3](03-token-design.md) |
| Smart account | A wallet that is itself a contract, which allows recovery, spending limits and sponsored fees | [Chapter 2](02-wallets-and-onboarding.md) |
| Smart contract | A program deployed on a chain that runs as written and is hard or impossible to change | [Chapter 4](04-smart-contract-requirements.md) |
| Source | Anything that creates tokens, such as a purchase or a referral | [Chapter 3](03-token-design.md) |
| Sponsored fees | Transaction fees paid by the product, so the user does not need to buy crypto first | [Chapter 2](02-wallets-and-onboarding.md) |
| Stablecoin | A token pegged to a currency | [Chapter 3](03-token-design.md) |
| Staking | Locking tokens in return for rewards | [Chapter 3](03-token-design.md) |
| Test network | A copy of a network for trials, where assets have no real value | [Chapter 4](04-smart-contract-requirements.md) |
| Token | A unit recorded on a chain that stands for an asset, a right or a record of something earned | [Chapter 3](03-token-design.md) |
| Transaction fee | The charge paid to the network for each write | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Upgradeability | Whether a contract's logic can be replaced after launch, and by whom | [Chapter 4](04-smart-contract-requirements.md) |
| Utility token | A token with a fixed use inside a product and no price promised or implied | [Chapter 3](03-token-design.md) |
| Validator | A party that checks transactions and confirms them to the chain | [Chapter 1](01-when-to-use-a-blockchain.md) |
| Wallet | Software that holds keys, signs transactions and shows balances read from the chain | [Chapter 2](02-wallets-and-onboarding.md) |
| Wallet address | The public identifier of an account. Safe to share, but it can be linked to activity | [Chapter 5](05-risk-and-compliance.md) |
