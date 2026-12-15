# Backrun-only searcher on pump.fun: what we run and how we behave

This page supports our application to the Harmonic Searcher Network. It describes how we trade, what we have measured
on Harmonic's public bundle endpoint, and the rules we hold ourselves to. Identity and contact details go through the
application and the KYC process, not this page. The trading code is private.

Figures are as of 15 December 2026, 07:54 UTC. Results are net of all fees.

## What we do

We make directional buys on pump.fun, each one directly behind the transaction that triggers it, and sell in a
separate transaction shortly after. This application covers four bots:

| Bot | Trigger | Our trade |
|---|---|---|
| Floor bot | A coin's creator sells on its bonding curve | One buy behind the creator's sell |
| Launch sniper | A new coin is created | One buy behind the creation |
| Dump bot | A large sell in a newly migrated PumpSwap pool | One buy behind the sell |
| Harmonic pilot (since 12 Dec) | A new coin's launch (491 of its 515 buys) or a buy by a followed wallet (24) | One bundle to Harmonic behind it |

These bots run no arbitrage and provide no liquidity. Our application lists the wallets of the pilot, the sniper and the
dump bot; the floor bot's hourly wallets are on request.

## Results and fees, 8-14 December 2026

| Bot | Result before landing fees | Fees paid to land trades | Net result |
|---|---|---|---|
| Floor bot | +57.1 SOL | 15.9 SOL | +41.1 SOL |
| Launch sniper | +14.2 SOL | 3.4 SOL | +10.7 SOL |
| Dump bot | +21.4 SOL | 20.5 SOL | +0.9 SOL |
| Harmonic pilot (from 12 Dec) | -0.6 SOL | 0.8 SOL | -1.4 SOL |
| **All four** | **+92.0 SOL** | **40.6 SOL** | **+51.4 SOL** |

Fees to land trades are the network fees, priority fees and tips on every transaction a bot sent, failed copies
included. They took 44% of what the trades made. The four bots traded about 4,900 SOL in the week. pump.fun's and
PumpSwap's own trading fees on that volume (an estimated 57 to 67 SOL) are not in the fees column; they are already
taken out of every figure.

## How we send today

The pilot sends one simulated bundle per trigger to Harmonic. The other three bots send through ordinary RPC and
landing services. On those routes we are not fast enough to take the place behind the sell with a single transaction,
so the floor and dump bots still have to compete for it with repeated copies of each buy. That is most of the
40.6 SOL above: more than 5 SOL a day for those two bots. With an auction seat they would send one bundle per
trigger, as the pilot does, and that spend would become bids.

## Rules we keep

| Rule | What it means in our system |
|---|---|
| Behind the user, never ahead | None of our buys executes before the transaction that triggers it, on any route or leader |
| Never around the user | We never place an order ahead of a user's transaction in order to sell after it. When one user sends several buys at once, we go behind all of them, never between them |
| One trigger, one bundle | On Harmonic each trigger leads to at most one bundle, and we do not race copies of it through other routes. The pilot sends this way today, and all our bots would with an auction seat |
| Checked before sending | Every bundle we send to Harmonic is simulated first. Bundles that would fail are not sent |
| Forwarded flow stays private | We would use forwarded transactions only to decide on a backrun of that same transaction inside the auction. No resale, no sharing, no use on other venues |
| On the record | We would file each backrun with the compliance server before it is sent, and keep our own matching log |
| Protected transactions | We honour `dontfront` and `jitodontfront` |

## Pilot on Harmonic's public bundle endpoint

Since 12 December 2026 a dedicated wallet has sent every buy and all but 4 of its 518 sales only to Harmonic's public
endpoint in Frankfurt, as single-transaction bundles.

- Wallet: `D2TgvVQxN4K8PGkYEpgyhp99Bn397B6Paw5r11jH3xpH`
- 1,346 bundles sent, 1,169 accepted, 1,032 landed (88% of accepted), 0 reverted on chain
- About 230 round trips a day, 0.05 SOL a buy, tip paid as priority fee (about 0.0009 SOL a transaction)
- Orders are sent only while a Harmonic validator leads
- A sale goes out by ordinary RPC only if Harmonic has not landed it within 150 seconds or 5 tries: 4 of 518 sales so far
- Daily loss stop of 1 SOL, at most three positions open

On the public endpoint our buy lands 2 or more slots after its trigger, usually 14 or more (about 3 seconds). The sale
is sent at the next usable Harmonic slot, a median of about 15 seconds after the buy. At that distance the pilot loses
about its fees, which is what we expected. It exists to show how we send, not to make money.

## Why we are applying

Our trades pay only directly behind the trigger. The floor bot made +41.1 SOL after all fees in 8-14 December by
winning that place on public routes, where it still has to compete for it, and our bots paid 40.6 SOL in fees to
land their trades that week. In a replay of six days of pump.fun trading, the place directly behind a followed
wallet's buy made +4.9% a lot, and one slot later lost 2% a lot, in every cut of the data. The fair way to get that
place is to bid for it in an open auction. That is what the Searcher Network offers, and it matches how we already
trade.

## Onboarding

We are ready for KYC and AML screening under our own name, for the signed agreement, for the compliance-server
integration and for the 7 to 14 day pilot on sandboxed validators. Signing keys stay on our own servers.
