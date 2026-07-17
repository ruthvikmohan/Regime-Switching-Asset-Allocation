# Regime-Switching-Asset-Allocation
An institutional-grade systematic asset allocation pipeline engineered for the WorldQuant University (WQU) MScFE 622 curriculum. This framework builds an adaptive multi-asset rotation strategy that dynamically shifts capital between Equities (SPY), Safe-Haven Bonds (TLT), and Gold (GLD). The allocation matrix is driven by a hidden volatility state space inferred via Hidden Markov Models (HMM) and Expectation-Maximization (EM) routines applied to the Chicago Board Options Exchange Volatility Index (VIX).

---

## 🔬 Core Quantitative Modules

### 1. Data Processing & Structural Alignment (`Step 1`)
* **Multi-Asset Ingestion:** Extracts daily historical adjusted closing vectors for the target asset universe (SPY, TLT, GLD, VIX) using common timeline alignments.
* **Returns Pipeline:** Transforms non-stationary nominal price paths into stationary continuously compounded log-returns
* **Volatility Profiling:** Maps absolute VIX changes (\(\Delta \text{VIX}_t\)) to isolate the underlying system shocks used as input features for regime modeling.

### 2. Volatility Regime Modeling via Latent HMMs (`Step 2`)
* **State-Space Architecture:** Models unobserved market conditions using discrete 2-state and 3-state Gaussian Hidden Markov Models.
* **Expectation-Maximization (EM):** Calibrates transition probability vectors via the Baum-Welch optimization framework:
  \[A = \{p_{ij}\} = P(S_t = j \mid S_{t-1} = i)\]
* **Path Decoding:** Extracts smoothed conditional state probabilities and infers the single most likely path of hidden volatility states using the Viterbi algorithm.

### 3. Model Information Criteria & State Selection (`Step 3`)
* **Statistical Pruning:** Compares candidate model spaces using total log-likelihood alongside strict penalization metrics to prevent overfitting:
  \[\text{AIC} = 2k - 2\ln(\hat{L}), \quad \text{BIC} = k\ln(n) - 2\ln(\hat{L})\]
* **Conditional Distribution Arrays:** Computes empirical mean (\(\mu_{i,s}\)) and variance (\(\sigma^2_{i,s}\)) vectors for each ETF, conditioned on the inferred state (\(s\)) to confirm economic interpretability (e.g., matching high-VIX regimes with equity drawdowns).

### 4. Systematic Portfolio Rotation Strategy (`Step 4`)
* **Rule-Based Allocation Map:** Constructs an asset weight matrix based on state profiles. In a long-only configuration, 100% of the portfolio is assigned to the asset with the highest historical mean return within the active regime:
  \[W_{i,t} = \mathbf{1}\left( i = \arg\max_j \mathbb{E}[R_{j} \mid S_t] \right)\]
* **Lookahead Bias Mitigation:** Enforces a mandatory 1-day execution lag. Decisions made based on information at day \(t\) are executed at the market close of day \(t+1\).

### 5. Multi-Asset Portfolio Backtester (`Step 5`)
* **Performance Matrix Engine:** Loops through the historical window to compute strategy return profiles, keeping track of transaction-lag adjustments.
* **Risk-Adjusted Diagnostics:** Reports core multi-asset tracking metrics: Cumulative Return, Annualized Compound Return, Maximum Drawdown, and annualized Sharpe Ratio.
* **Benchmark Comparison:** Evaluates strategy paths directly against two passive baselines: Buy-and-Hold S&P 500 (SPY) and an Equal-Weight portfolio (1/3 each, monthly rebalanced).

---

## 🛠️ Quantitative Tech Stack

* **Language Platform:** Python 3.10+
* **Hidden Markov Modeling:** `hmmlearn.hmm` (GaussianHMM engines using EM algorithms)
* **Data Retrieval & Mining:** `yfinance` API
* **Numerical Analysis Matrices:** `numpy`, `pandas`
* **Plotting & Visual Analytics:** `matplotlib`, `seaborn`
* **Interface Environment:** Jupyter Notebooks (`.ipynb`) / Google Colab

---

## ⚙️ Running the Pipeline Locally

1. Clone this repository:
   ```bash
   git clone https://github.com
   cd WQU-MScFE622-GWP2
   ```

2. Establish an isolated virtual environment and install system dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate  # For Windows use: venv\Scripts\activate
   pip install numpy pandas matplotlib seaborn jupyter yfinance hmmlearn
   ```

3. Launch the computational workspace:
   ```bash
   jupyter notebook
   ```

---

## ⚖️ Academic Integrity & AI Policy
This implementation adheres strictly to the **WorldQuant University Academic Policy Standards**. It is hosted openly purely as a peer-to-peer verification reference template for the MScFE curriculum. Hard copying or turning in sections of this framework directly will violate university honor codes and flag plagiarism filters in Turnitin.
