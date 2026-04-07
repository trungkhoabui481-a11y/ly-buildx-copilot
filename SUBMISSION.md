## Project Name
LY BuildX CoPilot - AI-assisted on-chain strategy co-pilot on X Layer

## Track
Skill Arena

## Contact
trungkhoabui481@gmail.com

## Summary
LY BuildX CoPilot is a reusable skill-oriented workflow that combines signal generation, risk controls, and execution guidance for X Layer trading scenarios. It focuses on practical decision loops: detect opportunities, enforce risk constraints, and produce execution-ready actions.

## What I Built
I built a reusable Skill Arena project for AI-assisted on-chain strategy operations. The project standardizes three pieces: (1) data-driven signal intake, (2) strict risk policy checks, and (3) execution recommendations with clear rollback conditions. It is designed for human-in-the-loop operation and reproducible evaluation.

## How It Functions
- Trigger: new market/signal events are ingested into a structured pipeline.
- Decision: the agent evaluates risk thresholds and strategy rules.
- Action: output is a deterministic action plan (entry, TP/SL, rollback conditions).
- Verification: performance is evaluated with path-based backtests and logged reports.

## OnchainOS / Uniswap Integration
- Module(s) used: OnchainOS (Wallet, Data) + optional DEX routing hooks
- How integrated: API-based wallet/status checks and data retrieval feed strategy evaluation; execution plans are produced in a structured format for deterministic runs.

## Proof of Work
- Agentic Wallet address: `AyBoiTUjchdVFj3XY8pNFTpk2UQJee2CFLGoZmJQdWWr`
- GitHub repo: TODO
- Deployment / live demo: TODO
- On-chain tx examples: TODO

## Why It Matters
Most agent submissions are either too generic or not operationally safe. This project emphasizes reusable structure, risk-first design, and real workflow execution discipline. It is useful for builders who need practical, modular AI trading operations rather than one-off demos.
