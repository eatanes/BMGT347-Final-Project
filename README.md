# Can Quantitative Allocation Beat a Simple 60/40 Portfolio?

**BMGT 347: Quantitative Financial Analysis - Final Project**
University of Maryland, Robert H. Smith School of Business, Fall 2026

| Member | Role |
|---|---|
| Edouard Atanesyan | Team lead, workflow integration |
| Offorbuike Nweke | Data pipeline |
| Kerry Techwei | Optimizers |
| Ashley Chimi | Backtest engine |
| Noah Combs | Figures and presentation |

---

## Research question

How should an investor allocate capital across major asset classes, and do quantitative
portfolio methods (minimum variance, maximum Sharpe, risk parity, covariance shrinkage)
beat simple diversification out of sample after transaction costs?

## Headline result

Over 190 out-of-sample months (January 2011 to October 2026), no quantitative method beat a
simple 60/40 stock/bond portfolio on a risk-adjusted basis. All of them beat naive equal
weighting, and all of them roughly halved maximum drawdown.

| Strategy | Ann. return | Ann. vol | Sharpe | Max drawdown | Turnover |
|---|---|---|---|---|---|
| 60/40 | 9.3% | 9.1% | **0.85** | -20.1% | 18% |
| Max Sharpe | 6.2% | 6.9% | 0.69 | -13.8% | 176% |
| Min variance (Ledoit-Wolf) | 4.0% | 4.4% | 0.57 | -12.1% | 68% |
| Minimum variance | 3.9% | 4.2% | 0.56 | -13.2% | 74% |
| Risk parity | 4.4% | 5.5% | 0.52 | -14.6% | 68% |
| Equal weight | 5.3% | 8.0% | 0.49 | -17.5% | 25% |

Net of 10bps transaction costs. Turnover annualized.

**Interpretation:** optimization is a risk-control tool, not a return-enhancement tool.

## Data

| Source | Series | Notes |
|---|---|---|
| Yahoo Finance (`yfinance`) | Daily adjusted closes for 11 ETFs | Adjusted prices include dividends and splits, so returns are total returns |
| FRED | `TB3MS`, 3-month T-bill rate | Shifted from first-of-month to month-end to align with returns |

**Universe (10 ETFs):** SPY, EFA, EEM, SHY, TLT, LQD, HYG, EMB, GLD, DBC.
AGG is downloaded only to construct the 60/40 benchmark and is not investable.

**Sample:** January 2008 to October 2026, 226 months, no missing values.
Out-of-sample evaluation: January 2011 to October 2026, 190 months.

## Methodology

Walk-forward backtest. Weights for month *t* use only returns through month *t-1*.
All optimizers share the same feasible set: weights sum to 1, no short sales, 40% cap per
asset. Solved with SLSQP. Rebalanced monthly, 10bps charged on turnover measured against
*drifted* weights.

## Reproducing the analysis

```bash
git clone https://github.com/eatanes/BMGT347-Final-Project.git
cd BMGT347-Final-Project
pip install -r requirements.txt
jupyter notebook notebooks/BMGT347_Final_Project_Quantitative_Allocation.ipynb
```

Run all cells top to bottom. The notebook downloads its own data, so nothing needs to be
supplied. Runtime is roughly 3 to 5 minutes, most of it in the sensitivity analysis.

It also runs unchanged in Google Colab; only `yfinance` and `pandas_datareader` need
installing there, and the first cell does that.

> **Note on exact reproduction.** The notebook pulls live data, so re-running it after
> October 2026 extends the sample and shifts the statistics slightly. To reproduce the
> report exactly, leave the `END` parameter in the parameter cell at its committed value.

## Validation

Checks that run inside the notebook:

1. **Constraints** - all 190 weight vectors sum to 1, no negatives, none above the 40% cap.
2. **Risk parity property** - realized risk contributions are equal where the cap does not bind.
3. **Independent recomputation** - the 60/40 Sharpe is rebuilt by a separate code path and matches.
4. **Reasonableness** - the 60/40 series is checked against the underlying SPY and AGG returns.
5. **Look-ahead test** - scrambling all future returns leaves historical weights unchanged.
6. **End-to-end replication** - re-running from clean reproduces every headline figure.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── notebooks/
│   └── BMGT347_Final_Project_Quantitative_Allocation.ipynb   # the full analysis
├── figures/                      # PNGs written by the notebook
│   ├── fig_correlations.png
│   ├── fig_growth.png
│   ├── fig_drawdown.png
│   ├── fig_weights.png
│   ├── fig_stress.png
│   └── fig_sensitivity.png
├── report/
│   └── BMGT347_Final_Report.docx
└── presentation/
    └── BMGT347_Final_Presentation.pptx
```

## Outputs

- **Final report:** [`report/BMGT347_Final_Report.docx`](report/)
- **Presentation:** [`presentation/BMGT347_Final_Presentation.pptx`](presentation/)
- **Analysis notebook:** [`notebooks/`](notebooks/)

## AI workflow

Claude (Claude Code / Claude Work) was the primary tool, with ChatGPT for conceptual checks
and GitHub Copilot for line-level completion. The team used a five-stage modular workflow -
Specify, Generate, Test, Correct, Validate - with a human gate at every stage. Testing and
validation were never delegated.

Two documented AI failures, both caught by checks rather than by reading output:

1. A request for 2008 crisis performance returned a clean table of `0.00%` for all six
   strategies with no error. The out-of-sample period starts in 2011, so the date slice was
   empty, and compounding an empty return series yields exactly `0.0`.
2. A draft slide claimed 60/40 took 15 months to recover its 2022 drawdown. The figure had
   never been computed. The real values are 17 months for 60/40 and 21 for Ledoit-Wolf
   minimum variance.

Full detail is in Appendix A of the report.
