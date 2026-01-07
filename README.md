# copper-quant-trad

A quantitative trading project for commodities like copper and gold.

## Gold Trading Strategy

This project includes a simple moving average crossover strategy for gold trading using the GLD ETF.

### Requirements

Install dependencies with:
```
pip install -r requirements.txt
```

### Running the Strategy

Run the backtest:
```
python gold_trading_strategy.py
```

This will download historical GLD data, apply the SMA crossover strategy, and generate a backtest plot saved as `gold_strategy_backtest.png`.

### Strategy Details

- Short-term SMA: 50 days
- Long-term SMA: 200 days
- Buy signal: Short SMA crosses above long SMA
- Sell signal: Short SMA crosses below long SMA

## Copper Trading Strategy

Similar to gold, but for copper using HG=F futures.

Run:
```
python copper_trading_strategy.py
```

Or use the notebook `copper_trading_notebook.ipynb` in VS Code.

Note: This is for educational purposes only. Not financial advice.