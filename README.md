# Aswini (`aswiniquant`)

Independent quantitative developer and researcher focused on **functional programming in OCaml**, **market microstructure**, **stochastic control**, and **statistical arbitrage**.

## Core Quantitative Systems (OCaml)

| Repository | Focus | Highlights | Verification |
| --- | --- | --- | --- |
| [ocaml-stat-arb](https://github.com/aswiniquant/ocaml-stat-arb) | Statistical Arbitrage | Johansen cointegration, Leung–Li (2015) optimal stopping, causal walk-forward regime gating | `dune runtest` + CI |
| [ocaml-market-maker](https://github.com/aswiniquant/ocaml-market-maker) | Optimal Market Making | Linearized HJB / GLT [6/6] Padé solver, Avellaneda–Stoikov, Hawkes/Poisson simulator | `dune runtest` + CI |
| [ocaml-matching-engine](https://github.com/aswiniquant/ocaml-matching-engine) | Market Microstructure | Deterministic limit order book kernel, event-driven simulator, invariant fuzz testing | `dune runtest` + CI |
| [ocaml-quant-risk](https://github.com/aswiniquant/ocaml-quant-risk) | Portfolio Risk | VaR/CVaR, Kupiec/Christoffersen backtests, Ledoit–Wolf & EWMA covariance, ERC allocation | `dune runtest` + CI |
| [ocaml-mc-pricer](https://github.com/aswiniquant/ocaml-mc-pricer) | Derivatives Pricing | Deterministic stochastic simulation, variance-reduced Monte Carlo, VaR/ES reporting | `dune runtest` + CI |
| [ocaml-game-solver](https://github.com/aswiniquant/ocaml-game-solver) | Mathematical Puzzles | Deterministic solvers, analytical derivations, and automated verification for combinatorics/game theory | `dune runtest` + CI |

## Featured Benchmarks

| [ocaml-stat-arb](https://github.com/aswiniquant/ocaml-stat-arb) | [ocaml-market-maker](https://github.com/aswiniquant/ocaml-market-maker) |
| --- | --- |
| ![Spread and Leung-Li Optimal Boundaries](https://raw.githubusercontent.com/aswiniquant/ocaml-stat-arb/main/docs/assets/stat_arb_boundaries.png) | ![Market-Making Regime & Latency Benchmarks](https://raw.githubusercontent.com/aswiniquant/ocaml-market-maker/main/docs/assets/mm_regime_benchmarks.png) |

## Stochastic Modeling & Foundations (Python / SQL)

- [mit-quant-state-space-ou](https://github.com/aswiniquant/mit-quant-state-space-ou) — Linear-Gaussian Kalman & RTS filtering, exact discrete Ornstein–Uhlenbeck estimation, Fisher/delta-method standard errors, and martingale diagnostics.
- [cs50-sql-trading-portfolio](https://github.com/aswiniquant/cs50-sql-trading-portfolio) — Normalized SQLite market-data and trading portfolio schema with integrity constraints, composite indexes, and automated pytest checks.
- [cs50p-black-scholes](https://github.com/aswiniquant/cs50p-black-scholes) — European option pricer, analytical Greeks, and Newton–Raphson implied volatility solver in Python.

## Stack & Engineering Standards

- **Languages:** OCaml (`dune`, `Alcotest`), Python (`NumPy`, `SciPy`, `pytest`), SQL (`SQLite`), LaTeX
- **Practices:** Zero-mutation functional architectures, strict compile-time invariants, causal prefix-invariance testing, and automated GitHub Actions CI across core repositories.

## About & Contact

Based in Chennai, India, preparing for undergraduate study in Fall 2027. Technical feedback and code reviews are always welcome.

- **Email:** aswinimathialaganxx@gmail.com
