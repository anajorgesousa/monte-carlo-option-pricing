# Monte Carlo option pricing

Pricing a European call option by Monte Carlo simulation in Python and checking the result against the Black–Scholes formula.

## Assumptions

| Input | Value | Source |
|---|---|---|
| Share price today | 100 euros | Hypothetical |
| Strike price | 105 euros | Hypothetical |
| Time to maturity | 1 year | Hypothetical |
| Volatility | 20% per year | Hypothetical |
| Risk-free rate | 2.96% | ECB 1-year spot rate for AAA-rated euro area government bonds, 30 November 2026, from the [ecb-yield-curve](https://github.com/anajorgesousa/ecb-yield-curve) project |

The share price follows a lognormal model under the risk-neutral assumption, so it grows on average at the risk-free rate. The ECB spot rates are continuously compounded, as the formulas require.

## Notebook

`monte_carlo_call_option.ipynb` – simulates the share price at maturity, calculates the option payoff in each scenario, discounts the average payoff to today, compares the estimate with the Black–Scholes price, builds a 95% confidence interval, shows how the estimate changes as the number of simulations grows from 100 to one million, and estimates the delta and the sensitivity of the price to volatility.

## Main findings

- With 100,000 simulations, the Monte Carlo price is 7.1029 euros and the Black–Scholes price is 7.1108 euros. The exact price lies inside the 95% confidence interval [7.0249, 7.1809].
- The option pays something in 41.9% of the scenarios.
- The half-width of the interval falls from 1.52 euros with 100 simulations to 0.025 euros with one million, in line with the 1/√n rule.
- With 100 simulations, the interval does not contain the exact price, because most payoffs are zero and the normal approximation behind the interval is poor with so few scenarios.
- The delta estimated by simulation is 0.4985, close to the Black–Scholes delta of 0.5016. Using the same random numbers for both prices keeps the simulation noise out of the difference.
- Moving the volatility from 20% to 15% or 25% changes the price by about 2 euros, far more than the simulation error. The main uncertainty in the price is the volatility assumption, not the numerical method.

## Limitations

A European call has an exact formula, so Monte Carlo is not needed in this case. It was chosen to test the method against a known answer. The model assumes a constant volatility and interest rate, and the share and option inputs are hypothetical.

## How to run

Tested with Python 3.12.

```
git clone https://github.com/anajorgesousa/monte-carlo-option-pricing.git
cd monte-carlo-option-pricing
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the notebook, for example in VS Code with the Jupyter extension.

## Licence

MIT License (see `LICENSE`).
