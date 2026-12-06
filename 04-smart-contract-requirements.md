# 4. Smart Contract Requirements

> A deployed contract is hard or impossible to change. The specification is where mistakes are cheapest. Worked example: a stamp contract for a shared cafe loyalty network (illustrative).

## 1. Why the spec matters more here

| Conventional software | Smart contract |
|---|---|
| Bug found, patch released | Bug found, funds may already be gone |
| Data can be corrected by an admin | State can be changed only by the rules written in |
| Logic is private | Logic and all calls are public |
| Rollback possible | No rollback |

## 2. Specification template

### Roles

| Role | Who | Can do |
|---|---|---|
| Operator | Network owner, multi-signature | Register and remove cafes, pause, set expiry period |
| Issuer | A registered cafe | Mint stamps for its own cafe id, confirm redemptions |
| Member | Any account | Hold stamps, redeem |
| Anyone | Public | Read balances and totals |

### State

| Item | Type | Meaning |
|---|---|---|
| issuers | Map of address to cafe id | Who may mint for which cafe |
| balances | Map of member and cafe id to count | Stamps held |
| mintedAt | Lots per member | For expiry |
| paused | Boolean | Emergency stop |

### Functions

| ID | Function | Caller | Preconditions | Effect | Event |
|---|---|---|---|---|---|
| F-1 | registerIssuer | Operator | Address not registered | Adds issuer | IssuerRegistered |
| F-2 | removeIssuer | Operator | Issuer exists | Removes mint right | IssuerRemoved |
| F-3 | mintStamp | Issuer | Not paused. Purchase reference unused | Adds 1 stamp to member for the issuer's cafe | StampMinted |
| F-4 | redeem | Member | Not paused. 10 unexpired stamps held | Burns 10 stamps, records a reward claim | RewardClaimed |
| F-5 | confirmReward | Issuer | Claim exists and is open | Marks the claim fulfilled | RewardFulfilled |
| F-6 | expire | Anyone | Stamps older than the expiry period | Burns expired stamps | StampsExpired |
| F-7 | pause and unpause | Operator | None | Stops or resumes F-3 and F-4 | Paused, Unpaused |

### Invariants

Statements that must always be true. Each one becomes an automated test.

| ID | Invariant |
|---|---|
| I-1 | Total supply = minted minus burned minus expired |
| I-2 | Only a registered issuer can increase any balance |
| I-3 | An issuer can mint only for its own cafe id |
| I-4 | A purchase reference can be used once |
| I-5 | No function moves stamps from 1 member to another |
| I-6 | A redemption burns exactly 10 stamps or reverts completely |
| I-7 | The operator cannot change a member's balance |

## 3. Non-functional requirements

| ID | Area | Requirement |
|---|---|---|
| N-1 | Cost | Mint costs less than a set fee ceiling on the chosen network, paid by the product |
| N-2 | Upgradeability | Stated up front: immutable, or upgradeable by multi-signature with a time delay |
| N-3 | Access control | Operator is a multi-signature account, never a single key |
| N-4 | Emergency stop | Pause halts minting and redemption, never withdrawals of user-owned assets |
| N-5 | Events | Every state change emits an event for indexing |
| N-6 | Privacy | No personal data on-chain. Purchase references are hashed |
| N-7 | Dependencies | Audited standard libraries only |

## 4. Common failure classes to specify against

| Class | Plain description | Spec response |
|---|---|---|
| Access control | A function anyone can call that should be restricted | Role on every function, tested |
| Reentrancy | A call out lets an attacker call back in mid-update | State updated before external calls |
| Arithmetic and rounding | Totals drift or overflow | Invariant I-1 |
| Replay | The same proof used twice | Invariant I-4 |
| Oracle or input trust | Contract believes bad outside data | Named trusted sources, sanity bounds |
| Upgrade abuse | Admin swaps the logic | N-2 with delay and public notice |
| Denial of service | A loop grows until calls fail | Bounded loops, batched expiry |

## 5. Test and assurance plan

| Stage | What | Exit criteria |
|---|---|---|
| Unit tests | Every function, every revert path | 100% of functions, all invariants |
| Property tests | Random sequences against invariants | 0 violations in 10,000 runs |
| Test network pilot | Real cafes, no real value | 2 weeks, 0 critical defects |
| Independent audit | External reviewer | All high and critical findings fixed |
| Launch limits | Caps on mint volume | Raised in steps |
| Monitoring | Alerts on pause, role change, unusual mint rate | Live before launch |

## 6. Sign-off checklist

- [x] Every function has a role, preconditions and an event
- [x] Invariants written and tested
- [x] Upgrade policy stated in user-facing terms
- [x] Operator keys held in a multi-signature account
- [x] No personal data on-chain
- [x] Audit report published
