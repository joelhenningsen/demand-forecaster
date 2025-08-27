# Demand Forecaster

Forecast daily prep quantities per category (Milk Tea, Fruit Tea, Smoothie, Slush, Coffee, etc.) using past sales + weather data.

## Quickstart
```bash
python -m src.data.aggregate_sales \
  --input data/raw/sales.csv \
  --output data/processed/cleaned_sales.csv
