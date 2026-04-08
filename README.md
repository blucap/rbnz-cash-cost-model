# RBNZ Cash Cost Model

This repository contains the Python/Jupyter notebook that produced the cost-curve
charts in the blog post:

> **[Average Thinking in a Marginal World](https://www.capitalissues.co/p/average-thinking-in-a-marginal-world)**  
> *Capital Issues* by Martien Lubberink

## Background

The Reserve Bank of New Zealand's (RBNZ) *Keeping Cash Local* consultation proposes
requiring banks to upgrade or establish roughly 1,293 full-service, multi-bank cash
service points (CSPs) at a rule-of-thumb cost of $100,000 per site per year.

The blog post argues that this is **average cost** thinking applied to a problem that
demands **marginal cost** analysis. The final sites added to meet the standard — in
remote, low-transaction-volume communities — are the ones that don't currently exist
precisely because they are uneconomic. Their marginal cost almost certainly exceeds
the $100,000 average.

## The notebook

`RBNZ_cash.ipynb` calibrates a standard cubic total cost function to the RBNZ's own
numbers (minimum average cost of $100,000 at a network of 2,159 CSPs) and produces
two charts:

1. **Total Cost curve** — with average cost rays from the origin, showing how AC
   changes as the network grows.
2. **Average Cost and Marginal Cost curves** — showing that MC = AC only at the
   minimum of the AC curve, and that MC > AC for every additional site beyond that
   point.

## Requirements

```
numpy
matplotlib
```

Install with:

```bash
pip install numpy matplotlib
```

## Usage

```bash
jupyter notebook RBNZ_cash.ipynb
```

or open in JupyterLab, VS Code, or any other notebook environment.

## Licence

MIT
