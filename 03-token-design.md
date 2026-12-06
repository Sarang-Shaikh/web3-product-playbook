# 3. Token Design

> A token is a product feature with legal consequences. Design the purpose first, the supply second, and take advice before launch. Nothing here is investment, legal or tax advice.

## 1. Token types

| Type | Common standard | Property | Use |
|---|---|---|---|
| Fungible | ERC-20 | Every unit is identical | Points, credits, currencies |
| Non-fungible | ERC-721 | Each token is unique | Tickets, memberships, collectibles |
| Semi-fungible | ERC-1155 | Many token kinds in 1 contract | Badges, game items, vouchers |
| Non-transferable | Bound to an account | Cannot be sold or moved | Credentials, attendance, reputation |

## 2. The purpose test

A token should do at least 1 of these for the user. If it does none, use a database row.

| Purpose | Question | Example |
|---|---|---|
| Access | Does holding it unlock something? | Members-only ordering window |
| Redemption | Can it be exchanged for a product or service? | 10 stamps for a free coffee |
| Proof | Does it prove something to a third party? | Attended the event |
| Portability | Is it useful outside your own app? | Accepted by partner venues |
| Governance | Does it carry a real vote on real decisions? | Community grants |

## 3. Design sheet

Worked example: a stamp token for a shared cafe loyalty network (illustrative).

| Decision | Options | Choice | Reason |
|---|---|---|---|
| Type | Fungible, semi-fungible | Semi-fungible | 1 stamp kind per cafe, 1 contract |
| Transferable | Yes, no | No | Stops resale and keeps it out of financial-product territory |
| Supply | Fixed, minted on demand | Minted on a verified purchase | Supply follows real activity |
| Who can mint | Anyone, cafes, operator | Registered cafe accounts only | Prevents self-issued stamps |
| Redemption | Burn on use | 10 stamps burned for 1 reward | Simple, auditable |
| Expiry | None, time-based | 12 months from mint | Limits open liability |
| Value | Tradeable price, fixed utility | Fixed utility, no price | A reward, not an asset |

## 4. Sources and sinks

Every token economy needs both. If tokens are created faster than they are used, they lose meaning.

| Source, creates tokens | Sink, removes tokens |
|---|---|
| Purchase | Redemption |
| Referral | Expiry |
| Promotion | Upgrade cost |
| Milestone badge | None: badges are kept |

| Check | Formula | Healthy |
|---|---|---|
| Burn ratio | Tokens burned / tokens minted, per quarter | 0.6 to 0.9 |
| Outstanding | Minted minus burned minus expired | Stable or slowly rising |
| Concentration | Share held by the top 1% of accounts | Low for loyalty, watch for abuse |

## 5. Regulatory red flags

If any row is yes, get specialist legal advice in each country before going further.

| Feature | Why it matters |
|---|---|
| Buyers expect the price to rise from your efforts | May be treated as a security or financial product |
| Token can be bought with money and cashed out | May be treated as stored value or e-money |
| Token is pegged to a currency | Stablecoin rules may apply |
| Rewards are paid for holding or staking | May be an investment or interest product |
| Sold to the public before the product exists | Fundraising rules may apply |
| Marketed with return or profit language | Advertising and consumer rules apply |

## 6. Safer defaults for a utility token

- [x] Non-transferable, or transferable only inside the product
- [x] Earned through use, not sold
- [x] Fixed utility, no price promised or implied
- [x] Expiry and terms written in plain language
- [x] No return, yield or profit language anywhere
- [x] Legal review recorded before launch

## 7. Requirements

| ID | Requirement |
|---|---|
| TK-1 | Only authorised issuers can mint |
| TK-2 | Mint requires a verified qualifying event |
| TK-3 | Redemption burns tokens atomically with granting the reward |
| TK-4 | Total supply equals minted minus burned minus expired, verifiable on-chain |
| TK-5 | Issuer rights can be revoked by the operator |
| TK-6 | The contract can be paused in an emergency |
| TK-7 | No function allows the operator to move a user's tokens |
