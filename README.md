# Analyzing U.S. Crime Data

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5)
![License](https://img.shields.io/badge/license-MIT-green)

A statistics project that collects U.S. crime data from four public sources, cleans it, and uses exploratory analysis, hypothesis testing and regression to answer questions about victims, offenders, under-reporting, recidivism and firearm laws.

## Data sources

| Dataset | Source | What it contains |
|---|---|---|
| National Crime Victimization Survey: personal **victimization** | [BJS / data.ojp.usdoj.gov](https://data.ojp.usdoj.gov/resource/gcuy-rt5g) | One row per reported victimization, with victim, offender and crime details |
| National Crime Victimization Survey: personal **population** | [BJS / data.ojp.usdoj.gov](https://data.ojp.usdoj.gov/resource/r4j4-fdwx) | About 5.6 million survey respondents, for normalising rates |
| **Recidivism** in Georgia, 2013–2015 | [NIJ / data.ojp.usdoj.gov](https://data.ojp.usdoj.gov/resource/ynf5-u8nk) | People released from prison and whether they were re-arrested within 3 years |
| **NIBRS** offence counts per state | [FBI Crime Data API](https://api.usa.gov/crime/fbi/sapi/) | Reported offences by type, state and year |
| **Firearm laws** per state | Spreadsheet `FirearmLawsPerState.xlsx` | Number of firearm laws in each state and year |

The notebook downloads the first four itself. The firearm-laws spreadsheet is not included and must be placed next to the notebook.

## What the analysis covers

1. **Data collection and cleaning:** download the datasets, map the numeric survey codes to readable labels using the codebooks, drop redundant columns and handle missing values.
2. **Exploratory analysis:** offence rates per year, the share of violent crime per state, homicide and violent crime trends, and how victimisation varies with age, gender, race, education and household income.
3. **Questions:** which non-fatal crime is most under-reported and how that relates to the victim–offender relationship; who is most and least at risk of violent victimisation; who is most likely to be treated at the scene after an injury; which offences have the highest same-offence recidivism; and whether younger people are more likely to reoffend.
4. **Hypothesis testing:**
   - *States with stricter firearm laws have lower violent crime rates.* p = 0.073 and a weak correlation (−0.18), so the null hypothesis could not be rejected.
   - *Crime rates increase over the years regardless of how strict the laws are.* p = 0.025, so the null hypothesis was rejected.
5. **Regression:** ordinary least squares models (statsmodels) with one-hot encoded features.
6. **Bonus:** a small neural network (scikit-learn `MLPClassifier`) that predicts re-arrest within 3 years from the Georgia records, with 67% test accuracy.

The full results and discussion are in the [technical report](reports/technical_report.pdf) and the [business report](reports/business_report.pdf).

## Running the notebook

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
export DATA_GOV_API_KEY=your-key          # Windows PowerShell: $env:DATA_GOV_API_KEY = "your-key"
jupyter notebook us_crime_analysis.ipynb
```

The FBI Crime Data API needs a free key from [api.data.gov](https://api.data.gov/signup/). The survey downloads are large and take a while. The notebook is saved with its outputs, so you can read the results without running it.

## Fixes in this version

- Removed the Google Colab drive mount and the `/content/` paths so the notebook runs anywhere.
- The API key is read from the `DATA_GOV_API_KEY` environment variable instead of being written in the notebook.
- The offender race labels had a missing comma that merged two labels and shifted the rest; the label `Femle` is now `Female`. The saved outputs still show the old labels until the notebook is re-run.
- The bonus model refitted its one-hot encoder on the test set, so test columns could differ from the training columns. It now reuses the training encoder.
- Clearer file names, and the reports moved to `reports/`.

## Project structure

```text
us_crime_analysis.ipynb   data collection, cleaning, analysis, tests and regression
reports/
  technical_report.pdf    methods and results
  business_report.pdf     findings for a non-technical audience
```

## Team

Youssef Mahmoud, Mohamed Helmy ElMalkh and Hossam Ashraf. Released under the [MIT license](LICENSE).
