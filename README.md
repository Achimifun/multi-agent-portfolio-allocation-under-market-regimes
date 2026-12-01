# Multi-Agent Portfolio Allocation under Market Regimes

Replication package for *Multi-Agent Portfolio Allocation under Market Regimes: Signal–State Complementarity, Transaction Costs, and Evidence from Chinese A-Shares*, submitted to *Risks*.

## Contents

- `code/`: Python source code for data acquisition, point-in-time panel construction, expert signals, gated allocation, backtesting, hypothesis tests, robustness analysis, tables, and figures.
- `data/`: A-share daily and monthly market data, security metadata, index data, and the panel manifest. The large derived monthly panel can be reconstructed from the daily data.
- `results/`: Experimental outputs, significance tests, robustness results, and secondary analyses.
- `figures/`: Research figures in PDF, PNG, and SVG formats.

The manuscript source and PDF are intentionally **not included** in this repository. The unrelated ETF research project and third-party FinRL/MASA implementations from the original local workspace are also excluded. Legacy utilities used only for Chinese-manuscript assembly, Chinese word counts, and numbered-citation formatting are omitted because they are not part of the Python empirical pipeline. All computational modules, empirical data, numerical results, and research figures from the corresponding submission package are retained.

## Software

The empirical and replication code is written in **Python 3**. The manuscript is written in **LaTeX**. Install the Python dependencies with:

```bash
python -m pip install -r requirements.txt
```

The principal numerical libraries are NumPy, pandas, SciPy, scikit-learn, statsmodels, Matplotlib, and PyArrow. Network access is required only to refresh public market data; the supplied data and archived results can be inspected without downloading new observations.

## Reproduction workflow

Run commands from the repository root. Individual scripts document their options through `--help`.

1. Inspect the archived data and panel construction in `code/panel_ashare.py` and `code/panel_build.py`.
2. Use `code/experiments.py` for the rolling A-share experiment.
3. Use `code/hypothesis_tests.py`, `code/stat_tests.py`, and `code/robustness.py` for statistical and robustness analyses.
4. Use `code/syseng_analysis.py` and `code/syseng_logit.py` for the secondary analyses.
5. Use the figure and table scripts to regenerate manuscript outputs from the archived results.

The default empirical protocol uses annual rolling test windows from 2014 to 2025, five-year training windows, one-year validation windows, and one-year test windows. The A-share sample contains 868 securities and 247 monthly formation dates. Public A-share market data are used solely for academic research.

## Evidence boundary

The repository preserves the reported empirical results. It does not claim causal identification from predictive associations, and it distinguishes statistical insignificance from evidence of no economic effect. Data timestamps, point-in-time filters, execution assumptions, and transaction costs are documented in the manuscript and panel construction code.

## Authors

Mingyu Fan and Yile Wang, School of Economics, Beijing Technology and Business University.

Corresponding author: Mingyu Fan (`2401050107@st.btbu.edu.cn`).
