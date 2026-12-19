# CO₂ Emissions of Cars — What Drives Them?

I analysed 7,385 car records to find what makes a car emit more CO₂, built a simple regression model to estimate it, and turned the results into recommendations.

**Result:** with only the fuel type and the fuel consumption, a linear model with 8 columns estimates a car's CO₂ to about **1 %** (average miss 2.4 g/km, R² = 0.998 on cars the model had not seen).

![CO₂ against fuel consumption, by fuel type](images/co2_by_fuel.png)

## Key findings

1. **CO₂ depends on which fuel a car burns and how much of it.** Each fuel gives its own straight line: 2.33 kg of CO₂ per litre for gasoline, 2.69 for diesel and 1.63 for ethanol (E85). The gasoline and diesel values agree with those published by the US EPA.
2. **Hybrids emit 27 % less CO₂ than similar cars.** The data has no hybrid column. I found them by comparing each car with similar cars, then checking names and city against highway fuel use.
3. **E85 looks worst on average, but not for the same car.** E85 cars average the highest CO₂ (276 g/km) because most are large vehicles. For 158 cars listed on both fuels, E85 uses 35 % more fuel but emits about 6 % less CO₂.
4. **292 duplicates were hidden by letter case.** The same car was written in capital and in small letters, so a normal duplicate check missed them.
5. **The file mixes two groups of data.** The model's errors had two peaks. I traced them to a small change in CO₂ per litre between the first two parts of the file and the rest. Adding it would cut the average miss to about 1 g/km.

## Models

| Model | Uses | Average miss (test) | R² (test) |
|---|---|:-:|:-:|
| Baseline | Always guesses the average | 48.0 g/km | 0.00 |
| **A · main model** | Fuel type and fuel consumption (one line per fuel) | **2.4 g/km** | **0.998** |
| B · design model | Engine, cylinders, class, transmission and fuel type, without fuel consumption | 18.0 g/km | 0.85 |

Model A estimates CO₂ when fuel consumption is known. Model B is for cars still being designed, where it is not. A larger model with 32 columns improved Model A by only 0.1 g/km in cross-validation, so I kept the simple one.

## Recommendations

- **Set targets on fuel consumption.** 10 % less fuel means about 25 g/km less CO₂ per car.
- **Support hybrids.** They save about 68 g/km for an average car.
- **Encourage smaller vehicles and engines** where a big one is not needed.
- **Do not rely on E85 alone.** It saves only about 17 g/km for the same car.

## Limits

- Only exhaust CO₂ is counted, not the CO₂ from producing the fuel.
- Electric and natural-gas cars are not covered.
- The results are links in the data, not proof of cause.

## How the notebook is organised

| Steps | Content |
|---|---|
| 1 – 2 | Understanding and cleaning the data |
| 3 – 6 | What is linked to CO₂, comparing fuels and classes fairly, unusual cars |
| 7 – 8 | Choosing columns (multicollinearity), building and comparing models |
| 9 – 10 | Testing on unseen cars, studying the errors, recommendations |
| End | Executive Summary, and Closing Notes with each decision, its reason and the lessons learned |

## Files

| File | What it is |
|---|---|
| `CO2_Emissions.ipynb` | The full analysis, with all outputs |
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
