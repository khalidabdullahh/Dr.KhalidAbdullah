# Abdullah Al Marjan: Research

Papers, code, data and notes from my research. Each project has its own folder.

I am an undergraduate in Computer Science and Engineering (B.Sc. Honours), National University, Bangladesh. I am interested in how collective behaviour emerges when many interacting parts move together without central control.

[ORCID](https://orcid.org/0009-0006-8945-7593) · [Website](https://khalidslab.pages.dev) · [GitHub](https://github.com/khalidabdullahh) · [CV](CV/)

---

## Research Interests

- Emergent collective behaviour in multi-agent AI systems.
- How network topology and communication limits affect coordination.
- Information-theoretic measures for detecting transitions between disagreement and consensus.

---

## Research Papers

### When Simple Correlation Is Enough

**Eigen-Entropy, Market Temperature and Portfolio Allocation** · Preprint, December 2026 · Not peer-reviewed

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25653450.svg)](https://doi.org/10.5281/zenodo.25653450)

[Paper (PDF)](Eigen%20Entropy%20Allocation/When_Simple_Correlation_Is_Enough.pdf) · [Code and data (zip)](Eigen%20Entropy%20Allocation/paper_reproducibility.zip) · [Concept notes](Eigen%20Entropy%20Allocation/CONCEPTS.md) · [AI use](Eigen%20Entropy%20Allocation/AI_USAGE.md) · [References](Eigen%20Entropy%20Allocation/reference/)

#### The question

Some portfolio models use a "temperature" to decide how cautious and diversified a portfolio should be. It is usually taken from external economic indices. Stocks also reveal something themselves: how closely they move together. So:

1. Can temperatures built from market synchronisation (eigen-entropy) do better than external ones?
2. Do complex eigen-entropy and network features tell us more than plain mean correlation?

#### Short answer

No to the first. For the second, very little in this study.

#### Method

- **Assets:** weekly S&P 500 and a 3-year Treasury proxy, 2001 to September 2026.
- **Signals:** public eigen-entropy features of a 347-stock panel; mean correlation; three market states refitted yearly on past data.
- **Portfolio:** a free-energy objective with an allocation temperature and a return temperature.
- **Testing:** one-week execution delay, 5 basis points cost, block bootstrap, placebo test.
- **Two designs:** A uses mean and standard deviation. B uses mean and variance and was **added after seeing A**.

#### Results, January 2018 to September 2026

| Model | Sharpe (A) | Max drawdown (A) | Sharpe (B) | Max drawdown (B) |
|---|---:|---:|---:|---:|
| No temperature | -0.28 | -9.4% | 0.25 | -26.5% |
| External (policy uncertainty, financial stress) | 0.05 | -10.1% | 0.59 | -16.6% |
| Mean correlation | -0.14 | -9.2% | 0.55 | -21.9% |
| Eigen-entropy (internal) | -0.19 | -10.3% | 0.40 | -15.7% |
| Hybrid | -0.05 | -10.2% | 0.60 | -15.6% |
| Static 60/40 | 0.69 | -17.5% | 0.69 | -17.5% |

| Test | Result |
|---|---|
| Sharpe difference, internal minus external, design A | -0.25 (95% interval -0.525 to -0.004) |
| Sharpe difference, internal minus external, design B | -0.19 (95% interval -0.52 to 0.10) |
| Placebo shifts doing at least as well as the internal signal | 42% (A), 33% (B) |
| Out-of-sample R² gain from mean correlation, future correlation | 10.2% |
| Further gain from eigen-entropy and network features | at most 0.4% |
| Volatility forecasting | the VIX helps; the synchronisation features do not reliably |

The static 60/40 portfolio had a higher Sharpe ratio than the main internal and external models in this period. In 2008 to 2017 several dynamic rules did better than the static portfolios, so neither approach dominates.

#### Figures

**Temperatures over time**

![Mean correlation and temperatures](Eigen%20Entropy%20Allocation/figures/fig_temps.png)

**Wealth after costs**

![Cumulative net wealth](Eigen%20Entropy%20Allocation/figures/fig_wealth.png)

**Equity weight, design B**

![Equity weights](Eigen%20Entropy%20Allocation/figures/fig_weights.png)

#### Reproduce

Download the zip, then:

```bash
pip install numpy pandas scipy scikit-learn matplotlib
unzip paper_reproducibility.zip -d paper
cd paper
python experiment.py sd     # design A
python experiment.py var    # design B
python make_assets.py       # tables and figures
```

Results are written to `out/`. Different library versions may change some numbers slightly.

#### Limitations

- One equity index, a synthetic bond return and only two assets.
- The stock panel contains only survivors.
- Data come from third-party mirrors; external series are not real-time vintages.
- Many variants are compared without multiple-testing correction.
- The design was formed knowing published results for the same years.

#### Builds on

- Nayar and Koneru (2026), [Thermodynamics of Asset Allocation](https://arxiv.org/abs/2612.41262)
- Kailasam et al. (2026), [Market States in Eigen-Entropy Space](https://arxiv.org/abs/2612.41379), with [public code and data](https://github.com/AbbinavSK/classifying-market-states-in-phase-space)
- Lakhani and Lakhani (2026), [Similar Returns, Similar Holdings?](https://arxiv.org/abs/2612.41277), related work

#### Cite

```bibtex
@misc{almarjan2026correlation,
  author    = {Al Marjan, Abdullah},
  title     = {When Simple Correlation Is Enough: Eigen-Entropy, Market Temperature and Portfolio Allocation},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25653450}
}
```

---

## AI use

I used Gemini to learn concepts. Claude was used to design the experiments, write and run the code, and draft the paper and these notes. Details are in [AI_USAGE.md](Eigen%20Entropy%20Allocation/AI_USAGE.md).

## Rights

Third-party papers and data keep their own authors' and providers' terms.
