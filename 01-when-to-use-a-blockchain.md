# 1. When to Use a Blockchain

> Most products do not need one. Decide with a test, not with enthusiasm.

## 1. The 5-question test

| # | Question | If no |
|---|---|---|
| 1 | Do several independent parties need to write to the same record? | Use a database |
| 2 | Do those parties lack a single operator they all trust? | Use a shared database run by that operator |
| 3 | Does the record need to be verifiable by outsiders? | Use signed logs or an audit trail |
| 4 | Is there an asset or right that users should hold and move themselves? | Use account balances in your own system |
| 5 | Can the product tolerate public data, transaction fees and irreversible writes? | Stop here |

4 or 5 yes answers: a chain is worth evaluating. 3 or fewer: a conventional system will be cheaper, faster and easier to change.

### Decision tree

The same 5 questions as a flowchart. Start at the top and stop at the first no.

```mermaid
flowchart TD
    Start(["Product idea"]) --> Q1{"1. Do several independent parties<br/>need to write to the same record?"}
    Q1 -- No --> E1["Do not use a blockchain.<br/>One party writes, so use a database."]
    Q1 -- Yes --> Q2{"2. Do those parties lack a single<br/>operator they all trust?"}
    Q2 -- No --> E2["Do not use a blockchain.<br/>Use a shared database run by that operator."]
    Q2 -- Yes --> Q3{"3. Does the record need to be<br/>verifiable by outsiders?"}
    Q3 -- No --> E3["Use a database with an audit log.<br/>Signed entries are enough for the parties."]
    Q3 -- Yes --> Q4{"4. Is there an asset or right that users<br/>should hold and move themselves?"}
    Q4 -- No --> E4["Use a database with an audit log.<br/>Keep balances in your own system."]
    Q4 -- Yes --> Q5{"5. Can the product tolerate public data,<br/>transaction fees and irreversible writes?"}
    Q5 -- No --> E5["Do not use a blockchain.<br/>Stop here."]
    Q5 -- Yes --> E6["Use a blockchain.<br/>Go to section 4 to choose where to run it."]
```

| First no at | Verdict | What to build instead |
|---|---|---|
| Question 1 | Do not use | A database |
| Question 2 | Do not use | A shared database run by the trusted operator |
| Question 3 | Use a database with an audit log | Signed logs or an audit trail |
| Question 4 | Use a database with an audit log | Account balances in your own system |
| Question 5 | Do not use | Stop here |
| No question, all 5 are yes | Use | n/a |

The tree is the strict reading of the test: one no ends it. The score above is more forgiving. If the tree stops you but you still have 4 yes answers, or an answer is "partly", treat the idea as worth evaluating and check it against the worked decisions in section 5.

## 2. What a chain gives and what it costs

| Gives | Costs |
|---|---|
| A shared record no single party controls | Every write has a fee and a delay |
| Assets users hold without your permission | Lost keys mean lost assets |
| Public verifiability | Data is public and permanent by default |
| Composability with other contracts and wallets | Bugs are public, and often not fixable |
| Programmable rules that run as written | Rules that run as written, even when wrong |

## 3. Product types

| Product | What is on-chain | Typical user | Main risk |
|---|---|---|---|
| Wallet | Keys and signing, balances read from chain | Consumers | Key loss, phishing |
| Exchange or on-ramp | Deposits and withdrawals | Consumers, traders | Custody, licensing |
| Stablecoin payments | Transfers of a tokenised currency | Merchants, remitters | Issuer and regulatory risk |
| Tokenised loyalty | Points or badges as tokens | Brand members | Complexity with no user benefit |
| NFT ticketing and membership | Proof of ownership or attendance | Event and community brands | Wallet onboarding friction |
| Supply chain provenance | Attestations by multiple parties | Enterprises | Bad data written permanently |
| Decentralised finance | Lending, swapping, staking logic | Crypto-native users | Contract exploits, regulation |

## 4. Where to run it

| Option | Character | Fits |
|---|---|---|
| Public layer 1 | Highest decentralisation, higher fees | High-value settlement |
| Layer 2 on a public chain | Lower fees, inherits base-layer security | Consumer apps with many small transactions |
| Permissioned chain | Known validators, private data | Consortia that will not go public |
| No chain, signed database | Central operator, verifiable log | Most cases that fail the test above |

Fees, speed and tooling change quickly. Check current figures for any network before committing.

## 5. Worked decisions

| Idea | Q1 | Q2 | Q3 | Q4 | Q5 | Verdict |
|---|---|---|---|---|---|---|
| Points for a single retailer | No | No | No | No | Yes | Database |
| Shared loyalty across 5 independent cafes | Yes | Yes | Partly | Yes | Yes | Worth evaluating |
| Internal approval workflow | No | No | No | No | No | Database |
| Event tickets resold between fans | Yes | Yes | Yes | Yes | Yes | Good fit |
| Customer medical records | Yes | Partly | No | No | No | Not on a public chain |

## 6. The hybrid default

Most shipped products keep almost everything off-chain.

| Layer | Lives | Example |
|---|---|---|
| Ownership and transfers | On-chain | Who holds the badge |
| Business rules that must be neutral | On-chain | Mint and burn rights |
| Profiles, personal data, content | Off-chain | Name, email, images |
| Search, analytics, notifications | Off-chain | Indexed copy of chain events |

Put on-chain only what must be shared, neutral and permanent.

## 7. Questions to answer before any build

- [x] Which of the 5 test questions are yes, and why
- [x] What breaks for the user if the chain part is removed
- [x] Who pays transaction fees
- [x] What happens when a user loses access to their wallet
- [x] What data is public forever
- [x] Which regulator could care, in which country
