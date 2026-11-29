# How to Buy New Crypto Before Listing: The 3 Routes, What Each One Costs You When It Fails, and Why 85% of Launches Trade Below Their Launch Valuation (Route Comparison + Pre-Market Worked Example)

Buying a token before it lists comes down to three routes, and the difference between them is mostly about who names the price and what you're left holding when the trade goes wrong. An OTC pre-market order leaves you with cash and no tokens if your seller walks away. A launchpad subscription leaves you with a fraction of the allocation you asked for. A DEX swap leaves you with tokens you may not be able to sell at any price.

Memento Research counted 118 token launches in 2025 and found roughly 85% were trading below their launch valuation. That number should shape how you read every "get in before the listing" pitch, including the three below.

> **If you want the short version:** name your own price and wait for a settlement date → OTC pre-market. Take a fixed price and accept that your allocation may shrink → launchpad subscription. The token already trades on-chain and you can verify the contract yourself → DEX. In all three cases the account and identity checks come first, so it's worth sorting them before a sale window opens: 👉 [create a Gate account and complete verification ahead of the next listing](https://bit.ly/GateVIP)

## The three routes side by side

Each row below describes the general mechanics of that route. Fees and collateral rules sit on each venue's own product page, and they change.

| Route | When you can buy | Who sets the price | When the tokens arrive | Main way you lose money |
| --- | --- | --- | --- | --- |
| OTC pre-market (exchange desk) | While the pre-market session runs, before spot trading opens | You do, by posting an order; each fill executes at the maker's price | At the announced settlement time, into your spot account | Seller default: you get your money back plus their collateral, but not the token. The pre-market price also has no direct link to the listing price |
| Launchpad or presale subscription | During the published subscription window | The project, fixed and announced before the window opens | At the distribution time on the event page; failed subscriptions are refunded within 24 hours | Oversubscription: the pool is split pro rata, so you receive a fraction of what you committed. Lock-ups vary by project |
| DEX swap | Once the liquidity pool is live on-chain | The pool, at the moment you swap | Immediately, when the swap confirms | Honeypot tokens you cannot sell, slippage in thin pools, bugs in unaudited contracts |

## Pre-market: you name the price, and you might get paid instead of delivered

Pre-market trading on a centralized exchange is an over-the-counter desk. Buyers and sellers post orders and get matched, and the transaction price is the maker's order price, not the taker's. One exchange's public documentation notes that after a December 22, 2025 rule update, orders match by price priority, so when a counterparty offers a better price than the one you posted, the trade executes at that better price. Partial fills are supported, which means half your order can sit open for days while the other half settles.

Both sides post money. The buyer locks the full order value; the seller locks collateral worth at least 100% of the tokens being sold. Collateral rates are set per token based on risk and market conditions, and the platform can change them, sometimes without announcing it first.

What happens when the seller doesn't deliver is the part worth understanding before you place an order. Take the standard example: 1,000 tokens at 0.50 USDT, order value 500 USDT, seller collateral 100%.

| Outcome at settlement | You lock | Seller locks | You end with | Seller ends with |
| --- | --- | --- | --- | --- |
| Seller delivers | 500 USDT | 500 USDT | 1,000 tokens | 500 USDT plus their 500 USDT collateral back |
| Seller defaults | 500 USDT | 500 USDT | 1,000 USDT (500 refund + 500 compensation) | Loses the 500 USDT collateral |
| Seller defaults after filling your 0.60 USDT maker bid with a 0.50 USDT sell order | 600 USDT | 500 USDT | 1,100 USDT (600 refund + 500 compensation) | Loses the 500 USDT collateral |

Read the third row twice. You posted a bid at 0.60, a seller hit it with a 0.50 order, so the trade executed at your price and you locked 600 USDT. When that seller defaulted, your compensation was calculated from their original 0.50 order price, not from the 600 you had on the line. You got 1,100 USDT back on 600 locked. That is a profit in cash, and it is also not the position you thought you had.

Fees work the same way: quoted per token, shown on each token's detail page. Following a September 30, 2026 announcement, one exchange charges zero pre-market trading fees, and the same page warns that where a token does carry a fee, it is still charged on failed delivery. Treat "zero fees" as a dated announcement, not a permanent feature, and check the individual token page.

Settlement timing is the other number to look at. LINEA's pre-market session stopped trading at 13:00 UTC on September 10, 2025, with settlement opening at 17:00 UTC. Four hours is short. Some tokens run much longer gaps, and during that gap your money is locked and you hold nothing.

Those rules come from MEXC's published pre-market documentation, which is a useful template for how these desks are structured. Terms differ by venue, so read the service agreement on whichever platform you use rather than assuming the numbers carry over: 👉 [set up your Gate account now so a settlement window doesn't catch you unverified](https://bit.ly/GateVIP)

## Launchpad subscriptions: fixed price, shrinking allocation

A launchpad removes the pricing question and replaces it with an allocation question. The project sets the sale price and publishes it before subscriptions open. You complete KYC, commit USDT or another supported token, and wait.

The trap most tutorials skip: a popular pool gets oversubscribed, and your allocation is divided pro rata. Commit 2,000 USDT to a pool that receives ten times its target and you may end up with 200 USDT worth of tokens. Lock-up periods vary by project, and a failed subscription is refunded within 24 hours. The launchpad FAQ at one exchange lists no separate subscription fee beyond the sale price itself.

Two products that get confused with launchpads work differently.

**Launchpool** pays you new tokens for staking existing ones. You redeem your stake whenever you like, and the featured token usually lists shortly after the staking programme ends. There is no fixed price and no allocation to miss.

**Kickstarter-style voting** asks you to commit between 5 and 100,000 MX to vote on pre-launch projects. The MX is not frozen during the vote, and voters on successful projects share an airdrop of the project's token. It is a vote with your balance as the weight, not a purchase.

## The DEX route: cheap to try, expensive to get wrong

The on-chain route is the only one where you can buy the moment a pool goes live, and the only one where a bad contract can take everything with no counterparty to compensate you.

| Chain | Wallets | DEX and aggregators |
| --- | --- | --- |
| Ethereum | MetaMask, Rainbow, Rabby | Uniswap, 1inch |
| Solana | Phantom, Solflare | Raydium, Orca, Jupiter |
| BNB Chain | Trust Wallet, MetaMask | PancakeSwap |
| Sui | Suiet, Ethos | Cetus, Aftermath |

Ethereum remains the busiest chain for new projects, which is why block explorers and data tools matter more here than anywhere else. Etherscan for contract checks, DEXTools for spotting what is actually trading, DeBank for tracking wallets, Dune for custom queries.

The costs are not just the swap. One exchange-operated DEX charges 1% per trade plus network fees, and supports Solana, BNB Chain, Base and TRON. Independent DEXes charge their own pool fees. Then there's slippage: a thin pool moves several percent against you on a modest order, and a honeypot token lets you buy but blocks the sell. Copy the contract address from the project's own channel and compare it character by character before you approve anything.

## What the 85% figure actually means

The Memento Research finding, cited in exchange documentation, is that about 85% of 2025's 118 token launches were trading below their launch valuation after listing. The same documentation states plainly that a pre-market price is not a forecast, and that there is no direct correlation between pre-market pricing and the eventual listing price.

Compare that with the assumption many buyers carry into this: that once a coin hits major exchanges it's too late to capture the big move. That idea appears in plenty of explainer articles as a reason to buy early. The launch data doesn't support it as a rule.

Presales are usually discounted, and a separate guide points out that some projects never pick up, with prices falling below the presale price once trading opens. Buying before listing is a way to lower your cost per token. It is not a way to lower your chance of losing money. The risks listed across these guides are consistent: thin liquidity after launch, scams and rug pulls, violent early volatility, regulatory uncertainty, and unaudited contracts.

## Presales and whitelists: the steps that actually gate your entry

A presale sells tokens directly from a project at a reduced price, often to whitelisted buyers only. The sequence is fixed, and skipping a step usually means you miss the window rather than get a second chance.

1. Find the project and confirm the sale is real, not a lookalike domain.
2. Register for the whitelist, which may mean following accounts, referring someone, or completing a form.
3. Set up a non-custodial wallet and fund it with the required asset (ETH, BNB, USDT).
4. Check the audit, the team, the roadmap and the community before sending anything.
5. Send funds during the sale window and record the claim instructions.

Most IDOs and presales require you to hold your own wallet, because centralized exchanges generally don't custody tokens that haven't listed yet. After the sale, distribution may be immediate or vesting over months. One guide notes that some projects allow trading at listing while others lock tokens, and the schedule depends entirely on the project.

## Exchange-run token sales as a reference point

Coinbase's most recent token sale, Monad on November 17, 2025, drew 85.8k participants across 70 countries and $269M committed. Allocation used a "filling up from the bottom" algorithm intended to spread participation widely, and unused funds were returned. The page warns that flipping a token, meaning selling or converting it soon after purchase, could lead to smaller allocations in future sales. Coinbase also states it receives fees from sellers for running the sale, which answers a question worth asking of any sale platform: who is paying whom.

## If you're holding on Gate afterwards

Once you own tokens, the account you bought through is where they sit, and Gate publishes specific terms for what you can do with idle balances there.

Gate's on-chain BTC mining product has a 0.001 BTC minimum, no lock-up, and redemption at any time. The platform currently references an annualized return of 3% including a 1% GT reward, settled daily, with the GT portion arriving on T+1.

Gate's On-Chain Earn newcomer campaign, Season 6, advertises a reference comprehensive APY of up to 100% on USDT staking powered by Spark. The event runs from November 10, 2026, 16:00 to November 16, 2026, 16:00 (UTC+8), and eligibility is checked against your account history at 08:00 on November 10, 2026: only users who had never held GUSD spot, never received GUSD distributions, and never used Gate On-Chain Earn qualify. That 100% is a maximum across subscription tiers with a limited reward pool, not a rate every participant receives. Interest accrues from D+1 and first pays out on D+2.

Those are published product terms, not a recommendation to stake anything. 👉 [Check the current Gate product pages for live rates and eligibility](https://bit.ly/GateVIP)

## Three questions that decide which route you use

**Is buying before listing always cheaper?** No. Presales usually carry a discount, but a meaningful share of projects trade below their presale price once listed, and roughly 85% of 2025's launches sat below their launch valuation.

**How long until I actually hold the token?** A DEX swap is immediate. A launchpad distribution happens at the time on the event page. A pre-market order settles at the announced settlement time, and the gap between trading halt and settlement can run hours or longer.

**Does the pre-market price predict the listing price?** No, and the platforms running these desks say so themselves. Pre-market pricing reflects what buyers and sellers guessed before trading opened, nothing more.

## Pick by what you can tolerate, not by what you hope

- You want to set the price yourself, you can wait for a settlement date, and you're fine receiving cash plus collateral instead of tokens if the seller defaults → pre-market.
- You want a fixed, published price and can live with a pro-rata slice of an oversubscribed pool → launchpad subscription. Add a launchpool only if you'd rather stake for tokens than buy them.
- You can read a contract address, check the pool's liquidity, and accept that nobody will compensate you if the token is a honeypot → DEX.

Two things to confirm before any order: the contract address or official announcement channel for the token (verify it against the project's own site, not a link someone sent you), and the exact settlement or distribution time plus any lock-up. Those two facts decide whether your money is working or just parked.

When you're ready to run the account side of any of the three routes, start here: 👉 [open a Gate account, finish verification, and review the products available to you](https://bit.ly/GateVIP)
