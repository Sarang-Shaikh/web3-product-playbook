# 2. Wallets and Onboarding

> The wallet is where most crypto products lose their users. Treat onboarding as the core product problem.

## 1. Custody models

| Model | Who holds the keys | User experience | Trade-off |
|---|---|---|---|
| Custodial | The provider | Email and password, familiar | Provider can lose or freeze funds. Usually regulated |
| Self-custody with seed phrase | The user | 12 or 24 words to store safely | Full control. Lose the phrase, lose everything |
| Embedded wallet | Split between user, device and provider | Social or email login, no seed phrase shown | Depends on the provider's key scheme |
| Smart account | A contract the user controls | Recovery, spending limits, sponsored fees | More moving parts, newer tooling |

## 2. Choosing a model

| Audience | Assets at stake | Recommended start |
|---|---|---|
| Mainstream consumers | Low value: points, badges, tickets | Embedded wallet, fees sponsored |
| Mainstream consumers | Money | Custodial with a licensed partner, or smart account with recovery |
| Crypto-native users | Any | Connect their existing wallet |
| Businesses | Treasury | Multi-signature or institutional custody |

## 3. Onboarding funnel

Measure every step. Figures are illustrative of a typical drop-off shape, not benchmarks.

| # | Step | Seed-phrase flow | Embedded flow |
|---|---|---|---|
| 1 | Lands on product | 100 | 100 |
| 2 | Starts sign-up | 60 | 70 |
| 3 | Creates wallet | 30 | 62 |
| 4 | Backs up or secures it | 18 | 58 |
| 5 | Funds it or receives first asset | 9 | 45 |
| 6 | Completes first action | 6 | 38 |

The steps that cost the most users are wallet creation and first funding. Remove or defer both where the product allows.

## 4. Friction and fixes

| Friction | Fix | Requirement |
|---|---|---|
| Seed phrase on first screen | Embedded or smart account. Offer export later | User can export keys once value is held |
| Needs tokens to pay fees | Sponsor fees for early actions | Fees for the first N actions are paid by the product |
| Wrong network selected | Detect and switch automatically | App prompts a network switch with 1 tap |
| Unreadable signing prompts | Human-readable transaction summaries | Every signature shows what moves and to whom |
| Fear of irreversible mistakes | Confirmation, small test amounts, address book | High-value actions need a second confirmation |
| Lost device | Recovery through guardians or a second factor | Recovery completes within a set time with a delay for safety |

## 5. Wallet requirements

| ID | Requirement | Measure |
|---|---|---|
| W-1 | A new user reaches their first asset without buying crypto | Completion rate |
| W-2 | No seed phrase is shown before the user holds value | Flow review |
| W-3 | Every signing request states asset, amount, recipient and fee in plain language | 100% of flows |
| W-4 | Recovery is possible without the original device | Tested end to end |
| W-5 | The user can leave: export keys or move assets out | Tested end to end |
| W-6 | Phishing-resistant sign-in | Passkey or equivalent supported |
| W-7 | Session limits on spending | Daily limit configurable |

## 6. Safety messages that work

| Moment | Message |
|---|---|
| First asset received | This is yours. Here is how to secure it |
| Before first transfer out | Transfers cannot be reversed. Check the address |
| Unknown contract asks to spend | This lets the app move your tokens. Approve only what you need |
| Recovery set up | You can now get back in if you lose this phone |

## 7. Metrics

| Metric | Formula |
|---|---|
| Wallet creation rate | Wallets created / sign-ups started |
| Activation rate | Users with a first on-chain action / wallets created |
| Time to first asset | Median minutes from sign-up to first asset held |
| Recovery set-up rate | Wallets with recovery configured / wallets holding value |
| Support contacts per 100 wallets | Contacts / wallets x 100 |
