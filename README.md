
# 3D Alpha Decay & Regime Shift Engine
## Creator / Dev
## tubakhxn
<img width="2989" height="1420" alt="image" src="https://github.com/user-attachments/assets/35a5fabf-2b2b-4552-988c-dbccfcb9acbe" />

## What is this project?
This is a full-featured, interactive quant research dashboard for:
- Generating multiple trading alphas (momentum, mean reversion, volatility carry)
- Computing rolling information coefficient (IC) and alpha decay half-life
- Detecting market regimes using Hidden Markov Models (HMM)
- Mapping alpha strength to detected regimes
- Rendering an interactive 3D surface (Time × Regime × Alpha Strength) with animation
- Providing UI sliders for lookback, transaction costs, regime sensitivity, and alpha decay speed
- Displaying a metrics panel (alpha half-life, regime persistence, turnover-adjusted returns)

Built with Python, NumPy, Pandas, Plotly, Streamlit, and scikit-learn.

## How to fork and run
1. **Fork this repository** using the GitHub interface (top right corner: Fork button).
2. **Clone your fork** to your local machine:
  ```bash
  git clone https://github.com/YOUR_USERNAME/3d-alpha-decay-regime-shift-engine.git
  cd 3d-alpha-decay-regime-shift-engine
  ```
3. **Install dependencies** (recommended: use a virtual environment):
  ```bash
  pip install -r requirements.txt
  ```
4. **Run the app**:
  ```bash
  streamlit run streamlit_app.py
  ```

## Project Structure

- alpha_engine/
  - __init__.py
  - data.py            # Data generation and loading
  - alphas.py          # Alpha signal generation (momentum, mean reversion, volatility carry)
  - regime.py          # Regime detection (HMM)
  - decay.py           # Alpha decay and half-life calculations
  - viz.py             # 3D Plotly visualization and animation
  - metrics.py         # Metrics calculations (half-life, regime persistence, turnover-adjusted returns)
- streamlit_app.py      # Main Streamlit dashboard
- requirements.txt      # All dependencies

## Notes
- Modular, readable code with clear quant logic comments
- All core logic implemented, no placeholders
- Single-command runnable via Streamlit



