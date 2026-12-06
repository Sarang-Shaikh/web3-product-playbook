# 6. Case: BeanPass, a shared cafe loyalty network

| Item | Detail |
|---|---|
| **Type** | Own side project |
| **Product** | Cafe loyalty using tokens and badges |
| **Scope** | A shared loyalty network across 5 cafes |
| **How** | Built on weekends with a developer, on a timeline of about 1 month |
| **Status** | Side project, pilot design |
| **My role** | Product owner and business analyst |

## 1. Why this product

I wanted to learn Web3 product work by shipping something small and real. Cafe loyalty is a domain I know, the value at stake is low, and 5 independent cafes sharing 1 programme is a case where a shared record has a genuine reason to exist.

## 2. Does it pass the test?

Applying the [5-question test](01-when-to-use-a-blockchain.md).

| # | Question | Answer | Note |
|---|---|---|---|
| 1 | Several independent parties write to the record? | Yes | 5 cafes issue stamps |
| 2 | No single operator they all trust? | Yes | Independent cafes are unlikely to let a competitor hold the ledger |
| 3 | Verifiable by outsiders? | Partly | Cafes can check each other's issuance |
| 4 | An asset users hold themselves? | Yes | Stamps and badges belong to the member |
| 5 | Tolerates public data, fees and irreversibility? | Yes | No personal data on-chain, low value, fees sponsored |

A single cafe would fail questions 1 and 2. The network of 5 is what makes the case.

## 3. Design options being weighed

These are the open choices and the direction each chapter of this playbook points to. They are working positions, not shipped decisions.

| Area | Options | Playbook direction |
|---|---|---|
| Wallet | Seed phrase, embedded, custodial | Embedded, so a customer never sees a seed phrase |
| Fees | Member pays, cafe pays, network pays | Sponsored, so a customer never buys crypto |
| Stamp token | Transferable, non-transferable | Non-transferable, earned through purchase only |
| Badges | Tradeable collectibles, bound achievements | Bound to the member |
| Minting | Cafe staff, automated from the till | Cafe account at the counter for the pilot |
| Redemption | At the issuing cafe, at any cafe | Any cafe, which is the point of a network |
| Settlement between cafes | None, periodic | Needs a rule: who bears the cost of a reward earned elsewhere |

## 4. The hard question: cross-cafe settlement

If a member earns 9 stamps at cafe A and redeems the free coffee at cafe B, cafe B carries the cost.

| Model | How it works | Trade-off |
|---|---|---|
| No settlement | Each cafe accepts it evens out | Simple. Unfair if traffic is uneven |
| Redeem where earned | Stamps are per cafe | Fair. Loses the network benefit |
| Periodic settlement | Monthly netting from the public record | Fair. Needs agreement and a payment step |
| Weighted redemption | Reward needs a minimum share of stamps from the redeeming cafe | Middle ground. Harder to explain |

The shared, verifiable record is what makes periodic settlement possible without one cafe trusting another's spreadsheet.

## 5. Pilot measures

| Measure | Why |
|---|---|
| Customers who complete sign-up at the counter | Onboarding friction |
| Time to issue a stamp | Must not slow the queue |
| Share of members visiting 2 or more cafes | The network effect, if it exists |
| Redemption rate | Whether the reward is felt |
| Cafe owner effort per week | Whether it survives after the pilot |

## 6. Working principles for the build

| Principle | Detail |
|---|---|
| The chain is the smallest part | Most of the work is onboarding, counter flow and cafe agreement |
| Hide the crypto | The customer should experience a stamp card, not a wallet |
| The business rule is the product | Cross-cafe settlement matters more than the token standard |
| Low value is a feature | A learning project should not hold anything worth stealing |

## 7. Related

- [Token design](03-token-design.md): the stamp token design sheet
- [Smart contract requirements](04-smart-contract-requirements.md): the stamp contract specification
- [loyalty-rewards-playbook](https://github.com/Sarang-Shaikh/loyalty-rewards-playbook): programme design and points economics
