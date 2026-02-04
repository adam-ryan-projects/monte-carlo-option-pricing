# monte-carlo-option-pricing
Monte Carlo simulation to price a European call option on silver futures. Estimates volatility from historical data, simulates future prices under geometric Brownian motion, and demonstrates convergence behaviour. Built in Python.

## What the project does

This project simulates thousands of possible future silver prices and uses them to estimate the fair price of a European call option. It demonstrates how Monte Carlo methods can be used to reason about uncertainty when analytical solutions are complex or unavailable.

**Key steps:**
- Pull historical silver prices from Yahoo Finance
- Estimate volatility from daily log-returns
- Simulate terminal prices under GBM
- Price the option by averaging discounted payoffs
- Test convergence as simulations increase

## Why it's useful

- Shows how to calibrate a model using real market data
- Demonstrates Monte Carlo simulation for financial applications
- Visualises the relationship between volatility, uncertainty, and option value
- Illustrates convergence behaviour (Law of Large Numbers in action)

## Key findings

- **Annualised volatility:** ~60%
- **Option price:** ~$21
- **Probability in the money:** ~38.5%
- **Convergence threshold:** ~50,000 simulations

## Visualisations

1. **Daily log-returns** — approximately normal with fat tails
2. **Simulated terminal prices** — log-normal, right-skewed
3. **Convergence plot** — estimate stabilises as simulations increase

## Getting started

### Requirements

- Python 3.8+
- NumPy
- pandas
- matplotlib
- yfinance

### Installation
```bash
pip install numpy pandas matplotlib yfinance
```

### Running the notebook

1. Clone the repository:
```bash
   git clone https://github.com/yourusername/monte-carlo-option-pricing.git
```
2. Open the Jupyter notebook:
```bash
   jupyter notebook monte_carlo_option_pricing.ipynb
```
3. Run all cells (Kernel → Restart & Run All)

## Project structure
```
├── README.md
├── monte_carlo_option_pricing.ipynb   # Main notebook
└── requirements.txt                    # Dependencies (optional)
```

## Author

Adam Ryan 

## Licence

This project is for educational purposes.
