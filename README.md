# CO₂ Emissions of Cars — What Drives Them?

An analysis of 7,385 car records to find what makes a car emit more CO₂, and later to predict it with a simple regression model.

**Status:** data cleaning and analysis (Steps 1–5) are complete. Modelling, evaluation and recommendations (Steps 6–10) are in progress.

![CO₂ against fuel consumption, by fuel type](images/co2_by_fuel.png)

## Key findings so far

1. **CO₂ depends on which fuel a car burns and how much of it.** Each fuel gives its own straight line: 2.33 kg of CO₂ per litre for gasoline, 2.69 for diesel and 1.63 for ethanol (E85). The gasoline and diesel values agree with those published by the US EPA.
2. **E85 looks worst on average, but not for the same car.** E85 cars average the highest CO₂ (276 g/km) because most are large vehicles. For 158 cars listed on both fuels, E85 uses 35 % more fuel but emits about 6 % less CO₂.
3. **292 duplicates were hidden by letter case.** The same car was written in capital and in small letters, so a normal duplicate check missed them. With 1,103 exact duplicates and one natural-gas car also removed, 5,989 cars remain.

## Files

| File | What it is |
|---|---|
| `CO2_Emissions.ipynb` | The analysis, with all outputs |
| `CO2_Emissions.csv` | The data: 7,385 rows, 12 columns |
| `Dataset_Description.pdf` | Meaning of each column |
| `requirements.txt` | Python libraries used |

## How to run

Needs Python 3.11 or newer.

```bash
pip install -r requirements.txt
jupyter notebook CO2_Emissions.ipynb
```

## Author

Akshay Math
