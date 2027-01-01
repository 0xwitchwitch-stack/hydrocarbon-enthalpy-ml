# Predicting the enthalpy of formation of hydrocarbons

Data: 804 readings averaged into 310 molecules (Yalamanchi et al., 2019, https://doi.org/10.1021/acs.jpca.9b04771).

| Features (linear model) | Cross-validation MAE (kcal/mol) |
|---|---|
| Always guess the average | 23.8 |
| Size, sp3 share, rotatable bonds | 10.1 |
| + double and triple bond counts | 1.80 |
| + allene and conjugation counts | 1.27 |

The bond counts helped because double bonds and triple bonds have different enthalpy, which is not properly separated in the features yet as my initial featrues could not tell them apart

A random forest did worse (2.97), probably because it approximates the trend of enthalpy of formation in steps when the relationship likely just linear instead

## Final result

On 62 test molecules the model had never seen, scored once at the end:

| | Cross-validation | Test set |
|---|---|---|
| MAE (kcal/mol) | 1.27 | 1.31 |
| RMSE (kcal/mol) | 1.70 | 1.74 |

[Predicted vs actual enthalpy](predicted_vs_actual.png)

The two columns are close, which means the model did not memorise the training data and should work on new molecules of a similar kind (hydrocarbons without rings)

## Limitations

- None of the molecules have rings, so the model will probably do worse on cyclic compounds, because it has never seen ring strain or aromatic stability.
- The data sources disagree by up to about 4 kcal/mol on some molecules.
- Few molecules are above 50 kcal/mol, so predictions there are less certain.

## How to run

1. Install the packages: `pip install -r requirements.txt`
2. Download `jp9b04771_si_001.xlsx` from the paper's supporting information and put it in a `data` folder.
3. Open `notebooks/01_explore.ipynb`, then click Restart and Run All.