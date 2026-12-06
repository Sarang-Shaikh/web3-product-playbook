# 5. Risk and Compliance

> Crypto products fail on security and regulation more often than on features. This chapter lists the risks and the questions to take to specialists. It is not legal advice, and rules differ by country and change often.

## 1. Risk register

Score = likelihood x impact, each 1 to 5. Scores are a worked example for a low-value loyalty product.

| ID | Risk | L | I | Score | Control |
|---|---|---|---|---|---|
| R1 | User loses access to their wallet | 4 | 2 | 8 | Embedded wallet with recovery |
| R2 | Smart contract bug | 2 | 4 | 8 | Invariants, audit, launch caps, pause |
| R3 | Operator key compromised | 2 | 5 | 10 | Multi-signature, hardware keys, time delay |
| R4 | Phishing of users | 3 | 3 | 9 | Clear signing prompts, education, domain monitoring |
| R5 | Issuer account misused to mint | 3 | 3 | 9 | Mint caps per issuer, anomaly alerts, revocation |
| R6 | Token treated as a regulated product | 2 | 5 | 10 | Non-transferable, no cash-out, legal review |
| R7 | Personal data written on-chain | 2 | 4 | 8 | Hash references only, design review |
| R8 | Network fees spike | 3 | 2 | 6 | Fee ceiling, batch writes, fallback queue |
| R9 | Third-party provider outage | 3 | 3 | 9 | Second provider, graceful degradation |
| R10 | Bridge or cross-chain failure | 1 | 4 | 4 | Stay on 1 network |

## 2. Security controls by layer

| Layer | Control |
|---|---|
| Keys | Multi-signature for operator roles. No single person can act alone |
| Contracts | Audited libraries, invariants, external audit, pause |
| Application | Human-readable signing, allow-lists, rate limits |
| Infrastructure | More than 1 node or provider, monitoring on contract events |
| People | Access reviews, incident runbook, no keys in chat or email |
| Users | Recovery set up, warnings before irreversible actions |

## 3. Compliance questions

| Topic | Question for a specialist |
|---|---|
| Classification | Is the token a financial product, security, e-money or none of these, in each country served? |
| Licensing | Does exchanging, holding or transferring assets for users need a licence or registration? |
| Customer checks | Are identity checks and transaction monitoring required, and from what threshold? |
| Transfer information | Do rules on sending originator and beneficiary details apply to transfers? |
| Sanctions | How are sanctioned addresses and persons screened? |
| Consumer protection | Are disclosures, cooling-off rights or complaint handling rules triggered? |
| Marketing | What can be said about value, and what must never be said? |
| Tax | How are tokens treated for the business and for users on issue, transfer and redemption? |
| Privacy | How is the right to erasure met when a chain cannot delete? |
| Accounting | How are issued tokens and any liability recorded? |

## 4. Privacy on an immutable ledger

| Rule | Detail |
|---|---|
| No personal data on-chain | Names, emails, phone numbers and receipts stay off-chain |
| Hash, do not store | Put a salted hash of a reference on-chain, the data in your database |
| Assume linkability | A wallet address tied to 1 purchase can be tied to all of them |
| Erasure by unlinking | Delete the off-chain mapping so on-chain records no longer identify a person |
| Decide before launch | What is written cannot be withdrawn |

## 5. Features that raise the regulatory bar

| Feature | Bar |
|---|---|
| Non-transferable badge earned through use | Lowest |
| Redeemable points with no cash value | Low |
| Transferable token with a market price | High |
| Holding customer funds or keys | High |
| Fiat on-ramp and off-ramp | High |
| Yield, staking rewards or lending | Highest |

Start at the top of this table and move down only with advice and a reason.

## 6. Incident runbook, first hour

| Minute | Action | Owner |
|---|---|---|
| 0 to 5 | Confirm the alert is real | On-call engineer |
| 5 to 10 | Pause affected contract functions | Operator signers |
| 10 to 20 | Assess scope: accounts, value, cause | Engineering lead |
| 20 to 30 | Notify leadership and legal | Incident lead |
| 30 to 45 | Public notice: what is paused, what users should do | Communications |
| 45 to 60 | Preserve logs, start root-cause analysis | Engineering lead |

## 7. Launch gate

- [x] Legal classification memo for each country served
- [x] Audit complete, high and critical findings fixed
- [x] Operator keys in a multi-signature account with named signers
- [x] Privacy review confirms no personal data on-chain
- [x] Incident runbook tested in a drill
- [x] Launch caps and monitoring live
