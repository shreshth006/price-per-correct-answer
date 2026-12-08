# Price per Correct Answer

Ranks [Telegraph](https://telegraphprotocol.com) providers by what a verified correct answer costs, not by a benchmark score on a public set. Workloads are JSON, so a team can swap in its own questions.

Telegraph Hackathon Season II, Apps & Agents track, Model Economy mission (use case #22).

**Live leaderboard:** https://telegraph-topaz.vercel.app/leaderboard.html · **Film (2:01):** https://youtu.be/HeNDF5LbJs4

This repository was split out of [nat-telegraph](https://github.com/shreshth006/nat-telegraph) on 8 Dec 2026 so the app has a home of its own. The commit history before that date is the shared history of that repository. The Telegraph client in `src/nat_telegraph/client.py` is the same one the nat-telegraph plugin uses.

## Install and test

```sh
pip install -e . pytest
PYTHONPATH=src python -m pytest tests
export TELEGRAPH_AGENT_KEY=0x...   # a Sepolia wallet with test USDC deposited in Telegraph escrow (scripts/fund_escrow.py)
```

## Run it

```sh
python -m nat_telegraph.benchmark --workload workloads/finance-ops.json --out results/X.json --related <your ids>
python -m nat_telegraph.leaderboard results/X.json > board.html
```

The benchmark buys each task in a business workload from the router's top pick and from named providers. It checks every answer against a truth fetched independently at run time: ECB rates via Frankfurter, Coinbase spot prices, and labels from the OFAC SDN list. For each provider it reports how many tasks it fulfilled correctly, how many answers were wrong or unusable, its median latency, the money spent, and **its cost per correctly fulfilled task**.

### Run of 1 Dec 2026 (23:16 UTC on 30 Nov), Sepolia, 33 paid asks at about $0.31

The full table is in `results/finance-ops-2026-12-01.md`. The rows and receipts are next to it.

- **The router sent all 6 tasks to 20260828.** That is our own miner, a related party, and it was correct on 6 of 6. ChainSight (302) was also correct on 6 of 6.
- **TxLens (9002) screened Rosoboronexport as `matched: false`.** The entity is on the OFAC SDN list as ROSOBORONEKSPORT OAO. That is a missed sanctioned entity. The evidence gate refused the answer because most of its fields were empty, so an agent using this package would not have acted on it.
- **Cp Coinbase (190069) answered an ETH price request with BTC's price** ($59,552). The extractor counted it as unreadable, not usable. Strictly, it is a wrong answer. For BTC, Cp Coinbase was not reachable directly, so nothing was charged.
- **OFAC SDN Entity Screen (78021)** returned a mostly empty answer for Siemens AG. The gate refused it.

## Layout

- `src/nat_telegraph/benchmark.py`: buys each task from the router's pick and from named providers, and checks each answer.
- `src/nat_telegraph/leaderboard.py`: turns result files into the leaderboard page.
- `workloads/`: the question sets. `results/`: every run, with its rows and receipts.

## Limits, stated plainly

- Testnet only (Ethereum Sepolia). Test USDC has no monetary value.
- Small workloads; text answers are judged by whole-word match.
- Our own miner, PREFLIGHT (20260828), is a related party and is labelled as one.
